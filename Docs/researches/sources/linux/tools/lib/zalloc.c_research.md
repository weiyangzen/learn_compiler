# Research: sources/linux/tools/lib/zalloc.c

## Purpose
Provides zero-allocation and free-and-null helpers for tools code.

## Important APIs/Data Structures
`zalloc(size_t size)` returns `calloc(1, size)`. `__zfree(void **ptr)` frees the pointed-to allocation and sets the caller’s pointer to NULL.

## Control Flow
`zalloc()` delegates directly to `calloc`. `__zfree()` calls `free(*ptr)` and then clears `*ptr`.

## Dependencies
Includes `stdlib.h` and `linux/zalloc.h`.

## Integration Points
Backs macros or helpers in `linux/zalloc.h` used by tools libraries for safer cleanup paths.

## Risks
`__zfree()` assumes `ptr` itself is non-NULL. `zalloc()` does not add diagnostics or overflow handling beyond `calloc()`.

## Test/Build Signals
Tests should verify zero-filled memory, NULL result on allocation failure, and pointer clearing after free. Build depends on the corresponding tools include header.
