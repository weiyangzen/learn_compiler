# Research: sources/llvm-project/libcxx/include/__cxx03/__random/uniform_int_distribution.h

## Purpose
Implements `std::uniform_int_distribution` and a private runtime-width independent bits adaptor used to draw unbiased integers over an inclusive range.

## Important APIs/Data Structures
Defines internal `__independent_bits_engine<_Engine, _UIntType>` and public `uniform_int_distribution<_IntType>` with nested `param_type {a, b}`, constructors, `reset`, generation overloads, accessors, min/max, equality, and stream operators.

## Control Flow
Generation computes the unsigned range width `rp = b-a+1`. A width of one returns `a`; a wrapped width of zero requests a full-width value. Otherwise the code computes the minimum bit width needed, draws that many bits through the internal adaptor, and rejects candidates greater than or equal to `rp` before offsetting by `a`.

## Dependencies
Includes `countl`, random validation, `log2`, conditional and unsigned type traits, `cstddef`, `cstdint`, `iosfwd`, and `limits`.

## Integration Points
This is the integer workhorse for many users and for library algorithms needing unbiased bounded integers. Its private adaptor mirrors the public `independent_bits_engine` but accepts runtime bit widths.

## Risks
Unsigned arithmetic intentionally wraps and is marked to disable UBSan unsigned integer checks. Range endpoints where `b-a+1` overflows are handled by the full-width path; changes here can introduce modulo bias or UB. Signed result types require careful unsigned conversion.

## Test/Build Signals
Known deterministic tests for small, power-of-two, non-power-of-two, signed negative-to-positive, full-range, and single-value ranges. Verify rejection behavior, stream round trips, and compile-time result-type validation.
