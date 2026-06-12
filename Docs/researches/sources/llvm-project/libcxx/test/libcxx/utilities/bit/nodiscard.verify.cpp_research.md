# Research: sources/llvm-project/libcxx/test/libcxx/utilities/bit/nodiscard.verify.cpp

## Purpose
Verifies C++20 `<bit>` algorithms are marked `[[nodiscard]]`.

## Important APIs/Data Structures
`std::bit_cast`, `bit_ceil`, `bit_floor`, `bit_width`, `byteswap` in C++23, count-leading/trailing functions, `has_single_bit`, and `popcount`.

## Control Flow
A function discards each result and expects a nodiscard warning for every call, with `byteswap` gated to C++23 and newer.

## Dependencies
Includes `<bit>` and `test_macros.h`; unsupported before C++20.

## Integration Points
Guards annotations on pure value-returning bit utilities.

## Risks
Diagnostic text is compiler-specific. The test has no runtime behavior.

## Test/Build Signals
Passing means every covered `<bit>` function warns when ignored.
