# Research: sources/linux/tools/include/linux/zalloc.h

## Purpose

`zalloc.h` declares small zero-allocation helpers used by Linux tools code. It provides a conventional `zalloc()` allocator and a pointer-clearing free helper.

## Important APIs/Data Structures

The API contains `void *zalloc(size_t size)`, `void __zfree(void **ptr)`, and the macro `zfree(ptr)` that casts the address of a typed pointer slot to `void **` before calling `__zfree()`.

## Control Flow

The header itself has no implementation flow. Typical semantics are allocation of zeroed memory and freeing followed by nulling the caller's pointer through indirection.

## Dependencies

It includes `<stddef.h>` for `size_t`. Implementations of `zalloc()` and `__zfree()` must be provided elsewhere in the tools tree.

## Integration Points

It integrates simple allocation patterns in perf and other tools, especially ownership cleanup paths where setting a pointer to null after free prevents repeated release.

## Risks

The `zfree()` macro expects an lvalue pointer expression; passing non-addressable expressions is invalid. The cast to `void **` assumes normal object pointer representation compatibility. Actual allocation failure and zeroing behavior depend on the out-of-line implementation.

## Test/Build Signals

Signals include successful linking with the implementation, tests that allocated memory is zeroed, freeing a non-null pointer clears it, and freeing an already-null pointer behaves as intended by the implementation.
