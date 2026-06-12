# Research: sources/gcc/libiberty/bcmp.c

## Purpose
This file provides the legacy BSD `bcmp` interface for environments that lack it. The implementation deliberately preserves `bcmp` semantics of equality testing without promising ordering information.

## Important APIs/data structures
- `bcmp(const void *s1, const void *s2, size_t count)` is the sole exported symbol.
- It delegates directly to `memcmp`.

## Control flow
The function performs no preprocessing or local iteration. It simply forwards both memory regions and the byte count to `memcmp` and returns that result.

## Dependencies
- Includes `<stddef.h>` for `size_t`.
- Requires a usable `memcmp` from the host environment.

## Integration points
- `Makefile.in` includes `bcmp.o` in `CONFIGURED_OFILES`, so configure can add it to `libiberty.a` where libc lacks `bcmp`.
- It is part of the library’s backward-compatibility layer for code written against older BSD interfaces.

## Risks
- Although `bcmp` callers should only care about zero versus nonzero, this wrapper inherits `memcmp`’s ordering return values, which could tempt misuse.
- The file assumes `memcmp` exists and is correct; there is no fallback logic here.

## Test/build signals
- `Makefile.in` has a dedicated compile rule for `bcmp.o`.
- Its presence in `CONFIGURED_OFILES` and `testlib.a` is the main build signal that this is a configure-driven libc replacement.
