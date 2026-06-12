# Research: sources/gcc/libssp/strcat-chk.c

## Purpose
Provides `__strcat_chk`, a manual checked implementation of `strcat` that tracks the remaining destination capacity while finding the terminator and appending the source string.

## Important APIs/data structures
- `char *__strcat_chk(char *dest, const char *src, size_t slen)`.
- Uses explicit pointer walkers `s1` and `s2` plus a temporary character `c`.
- Calls `__chk_fail()` whenever the remaining byte budget reaches zero before completion.

## Control flow
The function first scans `dest` for its terminator, decrementing `slen` for every byte inspected. If no terminator appears before the bound is exhausted, it aborts. It then restores one byte of budget for the existing terminator slot, backs `s1` up to the last valid character, and copies the source one byte at a time, again decrementing `slen` and aborting if the append would exceed capacity. It returns the original `dest`.

## Dependencies
Depends on `config.h`, `<ssp/ssp.h>`, optional `<string.h>` inclusion for consistency, and `__chk_fail()` from `ssp.c`.

## Integration points
`ssp/string.h` routes fortified `strcat` through `__builtin___strcat_chk`, which may bind to this implementation. Unlike the fixed-length memory wrappers, this file encodes its own string traversal because capacity depends on the current destination contents.

## Risks
The algorithm assumes `dest` is already a valid NUL-terminated string within `slen` bytes. If not, it aborts rather than continuing into memory corruption, but undefined behavior before reaching the check is still possible for invalid pointers.

## Test/build signals
Key runtime signals are successful appends when both the original destination string and appended source fit, and deterministic aborts when either `dest` lacks an in-bounds terminator or the concatenated result would overflow.
