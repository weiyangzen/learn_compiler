# Research: sources/llvm-project/libc/src/__support/float_to_string.h

## Purpose
Implements block-oriented floating-point to decimal digit generation for printf-style formatting, based mainly on the Ryu Printf algorithm with configurable table/calculation strategies.

## Important APIs/Data Structures
- `FloatToString<T>` exposes `is_nan`, `is_inf`, `is_inf_or_nan`, `get_positive_blocks`, `get_positive_block`, `get_negative_block`, `get_block`, `is_lowest_block`, and `zero_blocks_after_point`.
- Internal helpers compute logarithm approximations, table values, and `mul_shift_mod_1e9` for 9-digit decimal blocks.
- A long-double specialization uses a wide integer fixed-point representation unless long double is configured as float64/double-double or specialization is disabled.

## Control Flow
- Compile-time flags select mega long-double tables, dyadic-float calculations, integer calculations, no-table mode, or default Ryu tables.
- Positive and negative block generation use different table formulas depending on exponent sign.
- Long-double conversion caches integer blocks and streams fractional blocks by multiplying a fixed-point integer by `1e9`.

## Dependencies
- Depends on libc FP bits, dyadic float, big integers, common/assert/sign/macros, and Ryu constant headers unless table use is disabled.
- Consumes target type-property macros for long-double specialization selection.

## Integration Points
- Designed for printf conversion code that requests 9-digit blocks and handles final string formatting/rounding externally.
- Configuration flags trade binary size, speed, and precision for different libc deployment profiles.

## Risks
- The checkout contains duplicated source text in `get_table_positive_df` and a duplicated `get_positive_blocks` declaration line, which are likely build-breaking in this copy.
- Integer calculation modes can allocate very large stack integers and be extremely slow at long-double exponent extremes.
- Table indexing and lowest-block logic are tightly coupled to generated Ryu constants.

## Test/Build Signals
- Build tests should compile every configuration flag combination expected by the project, especially no-table, int-calc, dyadic, and long-double-specialized modes.
- Runtime tests should cover NaN/Inf, zero/subnormal/normal values, exponent extremes, long double variants, and formatting that crosses 9-digit block boundaries.
