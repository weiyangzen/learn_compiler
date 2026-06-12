# Research: sources/llvm-project/libcxx/test/std/utilities/format/format.formatter/format.formatter.spec/formatter.signed_integral.pass.cpp

## Purpose
This test validates signed-integer `std::formatter` specializations.

## Important APIs/Data Structures
The tested arithmetic types are `signed char`, `short`, `int`, `long`, `long long`, and conditionally `__int128_t`. The key APIs are formatter `parse` and `format`.

## Control Flow
Generic helpers parse a spec, verify parse termination, format a value, and compare output. `test_signed_integral_type` checks min/max representative values according to the width of the type, including 64-bit and 128-bit extremes where applicable.

## Dependencies
The file includes `<format>`, `<cassert>`, `<concepts>`, `<cstdint>`, `<iterator>`, `<memory>`, `<type_traits>`, and helper headers. It skips a known GCC always-inline issue.

## Integration Points
Signed integral formatters are used by ordinary formatting functions and also serve as bases for custom formatters like the `MoveOnly` formatter in `P2418.pass.cpp`.

## Risks
Boundary values, especially the most negative value and 128-bit limits, are easy to mishandle through negation or narrowing. Type-width-dependent branches must reflect target ABI sizes.

## Test/Build Signals
Success is runtime assertion success for `char` and optional `wchar_t`. Expected outputs include exact decimal strings for each boundary value.
