# Research: sources/linux/include/asm-generic/bitops/arch_hweight.h

## Purpose
Provides generic architecture hweight helpers that count the number of set bits in 8-, 16-, 32-, and 64-bit values.

## Important APIs/Data Structures
Defines `__arch_hweight32`, `__arch_hweight16`, `__arch_hweight8`, and `__arch_hweight64`, delegating to generic `__sw_hweight*` software implementations.

## Control Flow
Each inline function directly returns the corresponding software hweight result.

## Dependencies
Includes `asm/types.h` and expects the software hweight helpers to be available through the bitops include path.

## Integration Points
Used by `const_hweight.h` and generic bit-counting APIs when an architecture has no specialized popcount implementation.

## Risks
Performance may be lower than hardware popcount on capable CPUs, so architectures can override. Semantics must match exact population count for all widths.

## Test/Build Signals
Bitops and bitmap tests validate counts for zero, all ones, alternating bits, and high-bit-only values.
