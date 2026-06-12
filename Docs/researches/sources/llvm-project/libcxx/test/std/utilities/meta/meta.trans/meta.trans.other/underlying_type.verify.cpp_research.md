# Research: sources/llvm-project/libcxx/test/std/utilities/meta/meta.trans/meta.trans.other/underlying_type.verify.cpp

## Purpose
negative diagnostic test for C++20-and-later `std::underlying_type` on incomplete enums and non-enum types.

## Important APIs/Data Structures
- standard APIs under test: `underlying_type`, `underlying_type_t`
- local fixtures/data structures: `E1`, `E2`, `E3`, `E6`, `E7`, `E8`, `must`, `sizes`, `struct`
- local helper functions: `main`
- compile-time assertions: `0` `static_assert` occurrence(s)

## Control Flow
The verify harness forms invalid `underlying_type`/`underlying_type_t` uses and expects compiler diagnostics, with MSVC excluded.

## Dependencies
- headers: `type_traits`, `climits`, `test_macros.h`
- lit annotations: UNSUPPORTED: c++03, c++11, c++14, c++17; UNSUPPORTED: msvc
- test harness helpers: `test_macros`

## Integration Points
- Runs as a libc++ lit test under `libcxx/test/std/utilities/meta`, mapping directly to the C++ standard type-traits subclauses.
- The `.verify` suffix means clang-style expected diagnostics are checked by the libc++ test harness.
- Uses libc++ `test_macros.h` for portable assertions, standard-version gates, diagnostics, and vendor feature handling.

## Risks
This is a negative/verify test, so the expected failure mode is part of the contract; changing annotations or compiler diagnostics can break it without changing runtime behavior. Standard-version and platform annotations must stay aligned with trait availability and compiler support.

## Test/Build Signals
- lit directives: UNSUPPORTED: c++03, c++11, c++14, c++17; UNSUPPORTED: msvc
- build signal is compile-time checking through `0` static assertions plus any `ASSERT_SAME_TYPE`/diagnostic expectations.
- runtime signal is a zero-returning `main`; most semantics are checked before execution.
