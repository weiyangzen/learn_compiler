# Research: sources/llvm-project/flang/unittests/Evaluate/bit-population-count.cpp

## Purpose
This standalone test validates generic population-count and parity helpers for unsigned integer widths used by Flang common/evaluate code.

## Important APIs/Data Structures
- `Fortran::common::BitPopulationCount()` counts set bits.
- `Fortran::common::Parity()` reports odd/even set-bit parity.
- `MATCH` from `flang/Testing/testing.h` checks expected counts and booleans.
- The exercised data types are `std::uint64_t`, `std::uint32_t`, `std::uint16_t`, and `std::uint8_t`.

## Control Flow
`main()` first checks zero and all-ones values for each width. It then walks one-hot values and two-hot combinations, checking both the original value and bitwise complement for expected count and parity. The test completes through the shared testing harness.

## Dependencies
The file depends on `flang/Common/bit-population-count.h` and `flang/Testing/testing.h`. It uses only standard fixed-width unsigned types otherwise.

## Integration Points
Population count and parity feed integer intrinsic evaluation and low-level bit operations. This test gives a width-sensitive guard for code shared by evaluate and support libraries.

## Risks
The loops cover structured patterns rather than every value for large widths. Complement checks on narrower types require explicit casts; missed casts could accidentally widen the tested value.

## Test/Build Signals
The executable is declared by `Evaluate/CMakeLists.txt`. A passing run means the helper behaves consistently across the integer widths used by Flang bit intrinsics.
