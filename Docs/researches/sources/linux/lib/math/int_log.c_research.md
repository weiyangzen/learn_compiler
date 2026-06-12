# Research: sources/linux/lib/math/int_log.c

## Purpose
This file provides fixed-point integer logarithm helpers for base 2 and base 10. The return values are scaled by `2^24`, allowing fractional logarithm approximations without floating point.

## Important APIs/Data Structures
The exported APIs are `intlog2(u32 value)` and `intlog10(u32 value)`. A static 256-entry `logtable` stores approximated fractional `log2` values used by `intlog2`. `intlog10` uses `intlog2` and a fixed conversion factor to compute base-10 logarithms.

## Control Flow
`intlog2` warns and returns zero for input zero. For nonzero values it finds the most significant bit with `fls`, left-aligns the significand, indexes the lookup table using the upper bits, and linearly interpolates between adjacent table entries. `intlog10` scales the base-2 result by a reciprocal conversion constant.

## Dependencies
It depends on `linux/bitops.h`, `linux/int_log.h`, `linux/kernel.h`, `linux/types.h`, and `asm/bug.h`. The algorithm relies on 32-bit unsigned arithmetic and the fixed table layout.

## Integration Points
The symbols are exported for kernel users needing approximate logarithms. The file is always built by the math Makefile. The KUnit suite in `math/tests/int_log_kunit.c` tests base-2 and base-10 values, including zero behavior and `U32_MAX`.

## Risks
The result is approximate and fixed-point scaled, so consumers must not treat it as an exact mathematical logarithm. Input zero is mathematically undefined and only returns zero after a warning. Table interpolation and scaling constants must remain paired with the documented `2^24` format.

## Test/Build Signals
`CONFIG_INT_LOG_KUNIT_TEST` builds the KUnit tests. Expected values intentionally account for approximation error, so changes to table values or interpolation can require test updates.
