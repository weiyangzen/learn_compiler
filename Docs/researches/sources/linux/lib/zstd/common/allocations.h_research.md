# Research: sources/linux/lib/zstd/common/allocations.h

## Purpose
`allocations.h` provides Zstd allocation wrappers that honor a caller-supplied `ZSTD_customMem` allocator while falling back to default Zstd dependency allocation functions.

## Important APIs/Data Structures
- `ZSTD_customMalloc(size, customMem)` dispatches to `customMem.customAlloc` or `ZSTD_malloc`.
- `ZSTD_customCalloc(size, customMem)` uses custom allocation plus zeroing or `ZSTD_calloc`.
- `ZSTD_customFree(ptr, customMem)` dispatches to `customMem.customFree` or `ZSTD_free`.
- `ZSTD_customMem` comes from `<linux/zstd.h>`.

## Control Flow
Each wrapper checks whether the relevant custom callback exists. Allocation wrappers return the custom/default result; calloc zeroes custom allocations with `ZSTD_memset`. Free ignores `NULL` and otherwise calls the paired custom or default free routine.

## Dependencies
The header requests malloc primitives from `zstd_deps.h`, includes `compiler.h` for `MEM_STATIC`, and includes `<linux/zstd.h>` with `ZSTD_STATIC_LINKING_ONLY` to expose `ZSTD_customMem`.

## Integration Points
Zstd contexts use these wrappers to support caller-owned memory policies in kernel integration while preserving upstream Zstd's custom-memory API shape.

## Risks
`ZSTD_customCalloc()` assumes `customAlloc` returns a valid pointer before zeroing; a NULL custom allocation would be passed to `ZSTD_memset` unless the dependency implementation tolerates it. Mismatched custom alloc/free callbacks can leak or corrupt memory.

## Test/Build Signals
Tests should use default allocation, full custom allocation/free, custom allocation failure, and calloc zeroing verification. Compile users must define dependency allocation primitives through `zstd_deps.h`.
