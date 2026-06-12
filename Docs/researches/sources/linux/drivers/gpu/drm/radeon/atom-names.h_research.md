# Research: sources/linux/drivers/gpu/drm/radeon/atom-names.h

## Purpose
This header provides human-readable ATOM BIOS opcode, table, and I/O space names when `ATOM_DEBUG` is enabled.

## Important APIs/data structures
- `ATOM_OP_NAMES_CNT`, `atom_op_names[]` map 123 opcode indices to strings.
- `ATOM_TABLE_NAMES_CNT`, `atom_table_names[]` map 74 table indices to strings.
- `ATOM_IO_NAMES_CNT`, `atom_io_names[]` map I/O space indices to strings.
- When `ATOM_DEBUG` is not enabled, all counts are defined as zero and no arrays are emitted.

## Control flow
Compile-time control flow selects debug string arrays under `ATOM_DEBUG`; otherwise only empty count macros remain.

## Dependencies
The header includes `atom.h`, implying the names align with opcode and table definitions from the ATOM interpreter. It depends on debug code indexing arrays only when the corresponding count permits it.

## Integration points
ATOM debug tracing can use these arrays to turn numeric opcodes, table IDs, and I/O spaces into readable diagnostics while interpreting BIOS scripts.

## Risks
The arrays must stay aligned with ATOM opcode and table numeric values. If firmware or interpreter definitions grow without updating counts and arrays, debug output can be wrong or out of bounds. The arrays are `static char *`, so every including translation unit under `ATOM_DEBUG` gets its own copy.

## Test/build signals
With `ATOM_DEBUG` disabled, the header should add no arrays. With debug enabled, BIOS interpreter logs should print correct names for known opcodes and tables and guard indices against the count macros.
