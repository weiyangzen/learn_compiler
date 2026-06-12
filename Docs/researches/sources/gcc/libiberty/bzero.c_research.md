# Research: sources/gcc/libiberty/bzero.c

## Purpose
This file provides the deprecated BSD `bzero` API for zeroing memory on systems that do not offer it. It is a thin compatibility wrapper around `memset`.

## Important APIs/data structures
- `bzero(void *to, size_t count)` is the sole public routine.
- The implementation delegates to `memset(to, 0, count)`.

## Control flow
The function simply calls `memset` with a zero fill byte and returns. There is no local iteration or additional state.

## Dependencies
- Includes `<stddef.h>` for `size_t`.
- Requires the host environment to provide `memset`.

## Integration points
- `Makefile.in` places `bzero.o` in `CONFIGURED_OFILES`, letting configure add it when libc lacks the interface.
- `calloc.c` in this same subset calls `bzero`, making this wrapper part of an internal compatibility stack as well as a public one.

## Risks
- The API is deprecated and easy to confuse with modern `memset`-based code.
- Correctness depends wholly on `memset`; there is no fallback implementation here.

## Test/build signals
- `Makefile.in` has an explicit object rule for `bzero.o`.
- Its relationship to `calloc.c` is a local build signal that even simple compatibility shims can participate in intra-library dependencies.
