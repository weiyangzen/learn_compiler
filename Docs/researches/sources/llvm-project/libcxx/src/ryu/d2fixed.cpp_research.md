# Research: sources/llvm-project/libcxx/src/ryu/d2fixed.cpp

## Purpose
Implements Ryu fixed and precision scientific formatting for `double`, backing libc++ floating `to_chars` paths that need a caller-specified number of digits.

## Important APIs/Data Structures
Key APIs are `std::__d2fixed_buffered_n`, `std::__d2exp_buffered_n`, `std::__append_n_digits`, and `std::__append_nine_digits`. The file uses Ryu 1e9 digit blocks, `to_chars_result`, `__DIGIT_TABLE`, and precomputed power tables/offsets.

## Control Flow
The conversion decodes IEEE bits, handles zero directly, emits integer blocks for nonnegative binary exponents, emits fractional blocks for negative exponents, and applies tie-sensitive rounding. The exponential path also tracks the decimal exponent and appends an `e+NN` or `e+NNN` suffix.

## Dependencies
Depends on `<charconv>`, `<cstring>`, libc++ config/assert headers, and private Ryu common, fixed, digit-table, intrinsic, and power-table headers.

## Integration Points
Used by libc++ floating `to_chars` for fixed formatting and precision scientific formatting, and shared with the double shortest path for exact large integer fallback.

## Risks
Risks include buffer off-by-one errors, carry propagation across the decimal point, tie-to-even rounding, intrinsic versus portable multiply paths, and exponent table indexing at extremes.

## Test/Build Signals
Signals are libc++ `charconv` floating tests for fixed/scientific precision, halfway values, subnormals, large integral doubles, zero, and too-small output buffers.
