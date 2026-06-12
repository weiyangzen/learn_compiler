# Research: sources/libtool/libltdl/libltdl/lt__alloc.h

## Purpose
This internal header defines libltdl’s memory-allocation API and convenience macros, standardizing allocation, reallocation, duplication, and fail-fast behavior across the library.

## Important APIs/data structures
- Macros: `MALLOC(tp, n)`, `REALLOC(tp, mem, n)`, `FREE(mem)`, and `MEMREASSIGN(p, q)`.
- Global callback pointer `lt__alloc_die`, invoked when allocation failure handling is needed.
- Function declarations: `lt__malloc`, `lt__zalloc`, `lt__realloc`, `lt__memdup`, and `lt__strdup`.

## Control flow
This file is declarative. Callers include it to obtain typed allocation wrappers and the `FREE`/`MEMREASSIGN` macros that also null the caller’s pointer after release or transfer. Runtime control flow lives in the corresponding implementation, but the header establishes the contract that libltdl code should allocate through these wrappers rather than calling libc allocation functions directly.

## Dependencies
- Includes `lt_system.h` for `LT_SCOPE`, `LT_STMT_START`, and C/C++ declaration helpers.
- Uses standard `size_t` and `free()` from headers transitively available via `lt_system.h`.

## Integration points
- Included by `lt__private.h`, so it becomes part of the internal baseline for loader implementations and core libltdl code.
- The loader source files in this subset use `lt__zalloc`, `lt__strdup`, and `FREE`.

## Risks
- `FREE(mem)` and `MEMREASSIGN` evaluate lvalues with macro semantics, so misuse with expressions instead of simple variables would be unsafe.
- `MALLOC` and `REALLOC` multiply element count by `sizeof(tp)` without overflow checks visible at the header level.
- Allocation-failure behavior depends on the implementation behind `lt__alloc_die`.

## Test/build signals
- Build-time signal is successful inclusion and linkage against the allocation implementation.
- Runtime failures from allocation wrappers propagate as null returns and/or die-callback behavior used by higher-level libltdl code.
