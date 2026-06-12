# Research: sources/linux/tools/include/linux/const.h

## Purpose
Re-exports VDSO constant-construction helpers under the Linux tools include path.

## Important APIs/data structures
No local API; it exposes definitions from `vdso/const.h` such as typed constant helpers.

## Control flow
Single include behind a guard.

## Dependencies
Depends on `vdso/const.h`.

## Integration points
Used by headers such as `linux/arm-smccc.h` and `linux/mm.h` that need `_AC`-style typed constants.

## Risks
Any missing VDSO constant macro breaks downstream headers; this wrapper adds no fallback.

## Test/build signals
Compile users that rely on `_AC` and related constant macros.
