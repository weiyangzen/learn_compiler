# Research: sources/gcc/libiberty/bcopy.c

## Purpose
This file implements the deprecated BSD `bcopy` API as a portable overlap-safe byte copy routine. It exists so older code can keep using `bcopy` even on systems that only guarantee more modern memory functions.

## Important APIs/data structures
- `bcopy(const void *src, void *dest, size_t len)` is the only symbol.
- The algorithm uses forward and backward byte pointers to preserve correct behavior for overlapping regions.

## Control flow
The function compares `dest` and `src`. If the destination starts before the source, it copies bytes forward from the start. Otherwise it positions both pointers at the final byte and copies backward until `len` reaches zero. This mirrors `memmove`-style overlap handling without depending on libc `memmove`.

## Dependencies
- Includes `<stddef.h>` for `size_t`.
- Does not depend on other `libiberty` helpers or host string functions.

## Integration points
- `Makefile.in` lists `bcopy.o` under `CONFIGURED_OFILES`, so the object is supplied only where the platform needs this BSD compatibility symbol.
- It complements other memory-compatibility files in this subset such as `bcmp`, `bzero`, and `calloc`.

## Risks
- Pointer comparison between unrelated objects is technically delicate in standard C, though historically common in implementations like this.
- The backward-copy path computes `len - 1` before the loop, so it relies on the surrounding logic not being called with invalid pointers when `len == 0`.
- New code should not depend on this interface; it is preserved for legacy consumers.

## Test/build signals
- `Makefile.in` provides an explicit build rule for `bcopy.o`.
- The standalone implementation rather than a libc wrapper suggests overlap semantics were important enough to avoid depending on host behavior.
