# Research: sources/gcc/libgfortran/intrinsics/reshape_packed.c

## Purpose
Provides the contiguous-memory fast path for `RESHAPE` when result, source, and pad arrays are all packed.

## Important APIs and Data Structures
- `reshape_packed(char *ret, index_type rsize, const char *source, index_type ssize, const char *pad, index_type psize)`: byte-oriented helper with no descriptor logic.

## Control Flow
The function copies `min(rsize, ssize)` bytes from `source` into `ret`. If the result still needs more data, it repeatedly copies chunks from `pad` until `rsize` is satisfied. The helper is deliberately byte-based, leaving all descriptor interpretation to `reshape_generic.c`.

## Dependencies
- `libgfortran.h` for `index_type`.
- `string.h` for `memcpy`.

## Integration Points
Called from `reshape_internal` after higher-level code proves that source, pad, and result are contiguous in memory and that byte sizes are already computed correctly.

## Risks
- If `pad` is null or `psize` is zero while `rsize > ssize`, the loop would be invalid; correctness relies on prevalidation in the caller.
- Because the function works in raw bytes, it cannot enforce element alignment or semantic correctness on its own.

## Test/Build Signals
This file has no exported prototype in the snippet and behaves like an internal helper. The main signal is performance-oriented: contiguous reshapes should avoid per-element descriptor walking while preserving the same observable results as the generic path.
