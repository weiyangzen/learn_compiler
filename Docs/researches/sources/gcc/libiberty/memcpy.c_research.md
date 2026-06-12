# Research: sources/gcc/libiberty/memcpy.c

## Purpose
Implements `memcpy` in terms of BSD `bcopy` for portability.

## Important APIs/Data Structures
Exports `memcpy(void *out, const void *in, size_t length)`. No custom data structures are defined.

## Control Flow
The function delegates the copy to `bcopy(in, out, length)` and then returns `out`.

## Dependencies
Depends on an external `bcopy` declaration plus `ansidecl.h` and `stddef.h`.

## Integration Points
This is a compatibility bridge for systems that have `bcopy` but not standard `memcpy`.

## Risks
Semantics rely on the host `bcopy` implementation. Because `bcopy` traditionally allows overlap while `memcpy` does not, this fallback is permissive rather than risky, but it may mask misuse.

## Test/Build Signals
No self-tests are included. Link success and basic byte-copy behavior are the relevant signals.
