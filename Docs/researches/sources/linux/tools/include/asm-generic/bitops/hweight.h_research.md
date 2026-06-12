# Research: sources/linux/tools/include/asm-generic/bitops/hweight.h

## Purpose
Aggregates architecture and constant hweight definitions for the tools generic bitops layer.

## Important APIs/data structures
No new API beyond re-exporting hweight macros from `arch_hweight.h` and `const_hweight.h`.

## Control flow
The header has only include-time control flow: include guards load architecture hweight primitives before constant-aware wrappers.

## Dependencies
Depends directly on `asm-generic/bitops/arch_hweight.h` and `asm-generic/bitops/const_hweight.h`.

## Integration points
Pulled into the broader bitops include chain so callers can use `hweight*` without knowing the architecture fallback split.

## Risks
If either included header is missing or incompatible, all population-count users fail at compile time. There is no runtime behavior to validate in this file alone.

## Test/build signals
Compile-only coverage through `linux/bitops.h` users is the relevant signal.
