# Research: sources/gcc/libiberty/calloc.c

## Purpose
This file provides a fallback implementation of `calloc` for systems that lack one. It allocates storage with `malloc` and then explicitly zero-fills the result.

## Important APIs/data structures
- `calloc(size_t nelem, size_t elsize)` is the only exported symbol.
- It depends on externally declared `malloc` and on `bzero` from this portability layer.

## Control flow
If either dimension is zero, the implementation coerces both to `1`, matching historical practice of returning a non-null minimal allocation when possible. It then allocates `nelem * elsize` bytes with `malloc`. If allocation succeeds, it calls `bzero` on the full region before returning the pointer. A failed `malloc` returns `NULL`.

## Dependencies
- Includes `ansidecl.h` and `<stddef.h>`.
- Uses host `malloc`.
- Uses `bzero`, which may itself resolve to `libiberty`’s wrapper in this subset.

## Integration points
- `Makefile.in` lists `calloc.o` in `CONFIGURED_OFILES`, so it is selected only for hosts lacking a suitable libc `calloc`.
- The implementation composes with `bzero.c`, showing how individual compatibility files can layer atop one another.

## Risks
- There is no overflow check on `nelem * elsize`, so the allocated region can be smaller than intended on wraparound.
- The zero-size coercion is historical but may not match all modern caller expectations.
- Thread safety and failure semantics are inherited directly from the host `malloc`.

## Test/build signals
- `Makefile.in` provides a dedicated compile rule for `calloc.o`.
- The fact that it depends only on `ansidecl.h` in the makefile but calls `bzero` shows some runtime dependencies are intentionally looser than header dependencies.
