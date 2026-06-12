# Research: sources/llvm-project/libcxx/include/__numeric/gcd_lcm.h

## Purpose
Implements C++17 `std::gcd` and `std::lcm` for integral types.

## Important APIs/data structures
Important functions are internal `__abs_in_type<Result>(Source)`, public `gcd(T, U)`, and public `lcm(T, U)`. The implementation uses unsigned common types and compiler overflow checking for LCM.

## Control flow
`gcd` validates integral non-bool inputs, converts both arguments to absolute unsigned values, handles zero cases, and runs a binary GCD algorithm using trailing-zero counts and subtraction. `lcm` handles zero, divides one absolute value by `gcd`, multiplies by the other, and asserts no overflow.

## Dependencies
It depends on assertions, bit `countr_zero`, addressof, common type and integral traits, unsigned conversion traits, and numeric limits.

## Integration points
Included by `<numeric>` and used directly by user code and any standard-library code needing integer arithmetic utilities.

## Risks
Signed minimum values need careful absolute conversion. LCM overflow is a domain violation guarded by an assertion, not a recoverable error. Bool arguments must be rejected at compile time.

## Test/build signals
Tests should cover signed/unsigned mixes, negative inputs, zero inputs, minimum signed values, bool rejection, overflow assertions for `lcm`, constexpr evaluation, and varied integer widths.
