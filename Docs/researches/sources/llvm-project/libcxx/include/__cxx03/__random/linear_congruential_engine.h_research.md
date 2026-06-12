# Research: sources/llvm-project/libcxx/include/__cxx03/__random/linear_congruential_engine.h

## Purpose
Implements `std::linear_congruential_engine` and the standard `minstd_rand0`/`minstd_rand` typedefs for libc++ C++03.

## Important APIs/Data Structures
Defines internal arithmetic selector types `__lce_alg_picker` and `__lce_ta`, then `linear_congruential_engine<_UIntType, a, c, m>` with characteristics, constructors, seed overloads, `operator()`, `discard`, equality, and stream operators. Exports `minstd_rand0` and `minstd_rand` aliases.

## Control Flow
Compile-time logic selects full multiplication, partial modulo, Schrage, or 128-bit promoted arithmetic depending on overflow risk. Seeding normalizes zero when required for multiplicative generators. Generation advances `x = (a*x + c) mod m` or wraps naturally when `m == 0`. Seed-sequence initialization requests one or two 32-bit words based on modulus width.

## Dependencies
Includes seed-sequence detection, integer type traits, `cstdint`, and `iosfwd`. It optionally relies on unsigned `__int128` unless `_LIBCPP_HAS_NO_INT128` forces supported arithmetic modes only.

## Integration Points
This is a base engine for named engines and for subtract-with-carry seeding. It participates in standard engine serialization, comparison, and random adaptor composition.

## Risks
Arithmetic mode selection is the core risk: overflow avoidance must preserve exact standard sequences on 16-, 32-, and 64-bit result types. Seed normalization around zero for `c == 0` must not be altered. Stream format is a single state value and must remain stable.

## Test/Build Signals
Use known standard sequence vectors for `minstd_rand0` and `minstd_rand`, seed zero behavior, seed sequence paths for one- and two-word engines, `discard`, equality, and stream extraction/insertion. Build tests should cover no-`__int128` constraints if that configuration is supported.
