# Research: sources/llvm-project/libcxx/src/ryu/f2s.cpp

## Purpose
Implements shortest decimal conversion for `float` in libc++ `to_chars`, with fixed, scientific, general, and default formatting support.

## Important APIs/Data Structures
The main API is `std::__f2s_buffered_n`. Helpers include `__f2d`, `__to_chars`, `_Large_integer_to_chars`, `__floating_decimal_32`, float-specific power tables, and 32-bit multiply/shift helpers.

## Control Flow
The entry point decodes float bits, handles zero, bypasses Ryu for positive-exponent fixed integers, computes the shortest decimal interval, rounds the mantissa, and emits either fixed or scientific text. Large integers are printed from four 32-bit limbs using repeated division into 1e9 blocks.

## Dependencies
Depends on libc++ config/assert headers, `<charconv>`, `<cstdint>`, and private Ryu common, fixed, intrinsic, digit-table, float, and declaration headers.

## Integration Points
Backs finite `std::to_chars(float)` output and reuses digit append helpers shared with double fixed conversion.

## Risks
Risks include float exponent boundary handling, large integer limb arithmetic, default/general threshold parity with double rules, and vector/bool bit-scan assumptions.

## Test/Build Signals
Signals include float round-trip and shortestness tests, max finite float, subnormals, fixed/scientific threshold tests, powers of two/five, and buffer failure tests.
