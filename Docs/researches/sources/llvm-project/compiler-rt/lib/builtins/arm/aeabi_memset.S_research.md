# Research: sources/llvm-project/compiler-rt/lib/builtins/arm/aeabi_memset.S

## Purpose
Implements ARM EABI memory set and clear wrappers.

## Important APIs/Data Structures
Exports `__aeabi_memset`, aliases `__aeabi_memset4`/`8`, exports `__aeabi_memclr`, and aliases `__aeabi_memclr4`/`8`.

## Control Flow
`__aeabi_memset(dest, n, c)` swaps arguments to libc `memset(dest, c, n)`. `__aeabi_memclr` passes zero as the fill byte.

## Dependencies
Includes `../assembly.h`; depends on libc `memset`; may emit BTI landing.

## Integration Points
ABI helper for compiler-generated clear/set operations and alignment-specific aliases.

## Risks
Argument permutation is the core hazard; wrong order fills incorrect sizes or values.

## Test/Build Signals
Validate fill value and count ordering for all aliases.
