# Research: sources/llvm-project/libcxx/src/ryu/d2s.cpp

## Purpose
Implements shortest round-tripping decimal conversion for `double` in libc++ `to_chars`, including default, fixed, scientific, and general format selection.

## Important APIs/Data Structures
Primary APIs are `std::__d2s_buffered_n`, `__d2d`, `__to_chars`, and `__d2d_small_int`. `__floating_decimal_64` carries a decimal mantissa/exponent pair, while `__mulShiftAll` and Ryu power tables perform interval scaling.

## Control Flow
The entry point decodes the double, handles zero, optionally bypasses Ryu for large fixed integers, detects small integers, computes the legal shortest decimal interval, trims and rounds, then formats digits in fixed or scientific layout.

## Dependencies
Uses libc++ config/assert headers, `<charconv>`, and private Ryu headers for common math, double fixed fallback, double tables, intrinsics, digit output, and declarations.

## Integration Points
This is the main `std::to_chars(double)` finite-value path and delegates exact large fixed integer output to `__d2fixed_buffered_n`.

## Risks
Format threshold rules, trailing-zero handling, exact integer fallback, tie rounding, and architecture-specific 64x128 multiply/shift behavior are correctness-sensitive.

## Test/Build Signals
Signals include double round-trip tests, shortestness tests, default/general format thresholds, powers of ten, small integers, subnormals, and buffer exhaustion cases.
