# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

JSIS (Javascript Signed Integer Storage) is a TypeScript library for efficiently storing typed data within Int16Array buffers. It provides schema-based encoding/decoding of primitive types (string, boolean, integer, float) while maintaining a compact binary representation optimized for memory usage.

## Commands

### Build & Development
- `npm run build` — Build the library (ESM format) and minified version
- `npm run dev` — Build then run the compiled index
- `npm run predev` — Run build before dev (automatic)
- `npm test` — Run test suite
- `npm run pretesta` — TypeScript type check (automatic before test)

## Architecture

### Core Concept: Schema-Based Storage Model

JSIS separates data into two regions within an Int16Array:

1. **Header Region**: Metadata describing field layout (name, type, block size, index)
   - Negative values encode field names (char codes negated)
   - Followed by: block count, field index, type marker
   
2. **Storage Region (ROM)**: Actual data organized in rows
   - Each field occupies a fixed number of "blocks" determined by type and size
   - Fields are addressed by pointer = row * range + field offset
   - Type determines block count: boolean=1, integer=2, float=4, string=2 per character

### Type System & Encoding

Four supported types with different block allocations:
- **boolean**: 1 block, stores 0 or 1
- **integer**: 2 blocks (32-bit signed), encoded via Int32
- **float**: 4 blocks (64-bit double), encoded via Float64
- **string**: 2 blocks per character, each char split into low/high 16-bit words

### Key Abstractions

**Schema** (`defineSchema`)
- Defines field layout and validation rules
- Computed block counts determine total row size (range)
- Pre-computed header for serialization/parsing

**Runtime** (`parse`)
- Separates header metadata from storage data
- Returns stackPointer (where ROM region begins)
- Reconstructs field information from encoded header

**Scope** (`scope`)
- Object-like interface for row-based access
- Getter/setter proxies handle encode/decode automatically
- Supports `row(index)` to switch active row context
- Triggers `onUpdate` callback on mutations

### Key Methods & Their Purpose

**Encoding/Decoding**
- `encode(value)`: Converts primitive → Int16Array representation
- `decode(value, type)`: Converts Int16Array → primitive
- `clamp(value, type)`: Adjusts float values post-decode (CLAMP offset)
- `normalize(key, value, schema)`: Type coercion before write

**Storage Operations**
- `create(rows, ...fields)`: Allocate new ROM + schema
- `write(key, value, schema, rom, row)`: Encode and store value
- `read(key, schema, rom, row)`: Read and decode value
- `getPointer(key, schema, row)`: Compute byte address for field

**Utilities**
- `hash(key, row, size)`: Deterministic pseudo-random string generation using LCG
- `defineStorageProvider(files, size, namespace)`: Create dual storage (provider + database)
- `parse(chunk)`: Reconstruct schema and runtime from serialized header+ROM

## Common Patterns

### Creating & Populating Storage
```ts
const { rom, schema } = JSIS.create(8, 
  { key: 'name', type: 'string', size: 32 },
  { key: 'age', type: 'integer' },
  { key: 'active', type: 'boolean' }
);

JSIS.write('name', 'John', schema, rom, 0);
JSIS.write('age', 30, schema, rom, 0);
const name = JSIS.read('name', schema, rom, 0);
```

### Using Scope for Row-Based Access
```ts
const scope = JSIS.scope(schema, rom, (key, value, prev) => {
  console.log(`${key} changed: ${prev} → ${value}`);
});

const row0 = scope.row(0);
row0.name = 'Alice';  // Triggers onUpdate callback
const current = row0.name;  // Reads back normalized value
```

### Serialization & Reconstruction
```ts
const runtime = JSIS.parse(rom);
// runtime.header contains schema metadata
// runtime.rom contains the actual data region
// Can send header to reconstruct schema elsewhere
```

## Test Structure

Tests are organized by concern:
- `core.test.ts`: Constants, buffers, create, parsing, I/O operations, scopes
- `utils.test.ts`: Hash function collision detection across bit widths

Each test suite uses standard Node.js assert with describe/it blocks.

## Modification Guidelines

**Adding New Field Types**
- Add type to `JSIS.types` array
- Update `defineSchema` block calculation switch
- Update header type marker constants
- Implement encode/decode logic in respective methods
- Update type coercion in `normalize`

**Changing Storage Representation**
- Modify block allocation logic in `defineSchema`
- Update encode/decode to match new bit layout
- Ensure `clamp` and `normalize` handle new representation
- Add tests for boundary conditions (max value, overflow)

**Optimizing Pointer Calculation**
- Current implementation iterates field list in `getPointer`
- Schema pre-computes cumulative offsets for potential optimization
- Changes here affect read/write performance; benchmark with large field counts

## Constants Reference

- `BITS=16`: Word size for operations
- `RANGE=0xffff`: 16-bit max value (used for char splitting)
- `INTEGER=4`: Bytes needed for 32-bit int
- `FLOAT=8`: Bytes needed for 64-bit double
- `STRING=2`: Blocks per character
- `BOOLEAN=1`: Blocks for boolean
- `CLAMP=1/0x8000`: Epsilon adjustment for float normalization
