# Research: sources/llvm-project/libcxx/test/std/utilities/meta/meta.trans/meta.trans.other/result_of.deprecated.verify.cpp

## Purpose
verify-mode deprecation test for legacy `std::result_of` when C++20-removed type traits are re-enabled.

## Important APIs/Data Structures
- standard APIs under test: `result_of`
- local helper functions: `f`
- compile-time assertions: `0` `static_assert` occurrence(s)

## Control Flow
The file forms `std::result_of<decltype(f)&()>` and expects libc++ deprecation diagnostics in C++17 and later modes.

## Dependencies
- headers: `type_traits`
- lit annotations: UNSUPPORTED: c++03, c++11, c++14; ADDITIONAL_COMPILE_FLAGS: -D_LIBCPP_ENABLE_CXX20_REMOVED_TYPE_TRAITS
- test harness helpers: none visible in this file

## Integration Points
- Runs as a libc++ lit test under `libcxx/test/std/utilities/meta`, mapping directly to the C++ standard type-traits subclauses.
- The `.verify` suffix means clang-style expected diagnostics are checked by the libc++ test harness.

## Risks
This is a negative/verify test, so the expected failure mode is part of the contract; changing annotations or compiler diagnostics can break it without changing runtime behavior. Standard-version and platform annotations must stay aligned with trait availability and compiler support. Deprecated or removed trait coverage depends on libc++ feature macros that intentionally re-enable old APIs for testing.

## Test/Build Signals
- lit directives: UNSUPPORTED: c++03, c++11, c++14; ADDITIONAL_COMPILE_FLAGS: -D_LIBCPP_ENABLE_CXX20_REMOVED_TYPE_TRAITS
- build signal is compile-time checking through `0` static assertions plus any `ASSERT_SAME_TYPE`/diagnostic expectations.
- there is no runtime `main`; the compile or verify phase is the only signal.
