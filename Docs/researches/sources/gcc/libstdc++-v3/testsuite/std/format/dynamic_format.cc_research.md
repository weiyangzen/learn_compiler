# Research: sources/gcc/libstdc++-v3/testsuite/std/format/dynamic_format.cc

## Purpose
Checks C++26 `std::dynamic_format` support and the related internal dynamic-format-string pathway.

## Important APIs/Data Structures
Important APIs are `std::dynamic_format`, `std::format`, `std::format_string`, `std::wformat_string`, and the internal `std::__format::_Dynamic_format_string<char>` helper.

## Control Flow
`test_char` and `test_wchar` format using runtime-owned format strings, `test_internal_api` exercises the internal helper directly, and several `static_assert`s verify noexcept construction and the xvalue non-constructibility rule before `main` runs the three runtime helpers.

## Dependencies
It includes `<format>` and `testsuite_hooks.h>`.

## Integration Points
This test covers the newer runtime-format-string API layer that sits above ordinary compile-time checked `format_string` construction.

## Risks
It mixes public and internal API coverage, so internal implementation refactors may require synchronized test edits even if the public behavior remains correct.

## Test/Build Signals
The `c++26` runtime directive and the `static_assert` constructibility checks are the test/build signals.
