# Research: sources/gcc/libstdc++-v3/src/c++17/ryu/common.h

## Purpose
This header provides low-level shared helpers for the embedded Ryu floating-to-decimal implementation. It centralizes small arithmetic approximations and bit reinterpretation utilities used by multiple Ryu translation units.

## Important APIs/data structures
- Platform macro `RYU_32_BIT_PLATFORM` is set for 32-bit MSVC x86/ARM targets.
- Numeric helper functions:
  `decimalLength9`
  `log2pow5`
  `pow5bits`
  `ceil_log2pow5`
  `log10Pow2`
  `log10Pow5`
- Bit-cast-style helpers:
  `float_to_bits`
  `double_to_bits`
- No persistent data structures are defined; the file is a collection of `static inline` utilities.

## Control flow
Each helper is intentionally tiny and branch-light:
- `decimalLength9` determines the digit count of a sub-billion integer by descending threshold checks.
- `log2pow5`, `pow5bits`, `ceil_log2pow5`, `log10Pow2`, and `log10Pow5` use fixed-point multiply-shift approximations with asserted input ranges.
- `float_to_bits` and `double_to_bits` use `memcpy` into integer storage to avoid aliasing issues while preserving the exact bit pattern.

## Dependencies
- The file assumes `assert`, `memcpy`, fixed-width integer types, and surrounding includes are available from the including translation unit.
- It is designed to be embedded into Ryu `.c` files rather than compiled standalone.

## Integration points
- Consumed by the local Ryu sources included into `floating_to_chars.cc`, especially `d2fixed.c` and other decimal-conversion routines.
- `double_to_bits` is directly used by `d2fixed_buffered_n` and `d2exp_buffered_n` in `d2fixed.c`.
- `decimalLength9` is used for block-length decisions in decimal output assembly.

## Risks
- The approximation helpers rely on documented input bounds; misuse outside those bounds would silently produce wrong results except in assertion-enabled builds.
- Because the header expects certain surrounding includes, incorrect standalone use would fail or produce missing-declaration issues.
- The bit reinterpretation functions depend on exact type widths and the caller’s inclusion environment.

## Test/build signals
- Assertions encode the intended numeric domains for every approximation helper.
- The absence of standalone includes is itself a build signal: this header is meant to be included from Ryu implementation units with the proper environment already established.
