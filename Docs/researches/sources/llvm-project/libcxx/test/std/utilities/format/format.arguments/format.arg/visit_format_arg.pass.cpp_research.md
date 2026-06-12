# Research: sources/llvm-project/libcxx/test/std/utilities/format/format.arguments/format.arg/visit_format_arg.pass.cpp

## Purpose
This test validates the deprecated free function `std::visit_format_arg` across the standard formatting argument alternatives. Deprecation warnings are disabled so behavior remains covered after C++26.

## Important APIs/Data Structures
The APIs are `std::make_format_args`, `std::basic_format_args::get`, and `std::visit_format_arg`. The test matrix covers bool, character normalization, signed and unsigned integers, floating-point values, strings and string views, pointers, and `__int128` extension values observed as `basic_format_arg::handle`.

## Control Flow
Helper templates create a one-argument store, retrieve argument zero, and visit it with a lambda asserting the exact visited type and value. `test<CharT>()` runs the matrix for `char` and conditionally `wchar_t`.

## Dependencies
The file includes `<format>`, `<algorithm>`, `<cassert>`, `<limits>`, `<type_traits>`, and local helpers `constexpr_char_traits.h`, `make_string.h`, `min_allocator.h`, and `test_macros.h`.

## Integration Points
This is the legacy visitor API used by pre-C++26 code and by some tests through version branches. It exercises the same argument-store normalization as `basic_format_args::get`.

## Risks
Because the free function is deprecated, implementation changes might accidentally reduce coverage or route it differently from the member visitor. Platform-dependent integer width and `char` signedness remain sensitive.

## Test/Build Signals
Success is runtime assertion success with deprecation warnings disabled by `ADDITIONAL_COMPILE_FLAGS`. The file is skipped for a known GCC always-inline issue.
