# Research: sources/llvm-project/libcxx/test/std/time/time.cal/time.cal.weekday/time.cal.weekday.nonmembers/minus.pass.cpp

## Purpose
This libc++ conformance test validates the `minus arithmetic` surface of `std::chrono::weekday`. It combines compile-time checks with runtime assertions to ensure the C++20 calendar API preserves the observable values promised by the local standard-summary comments.

## Important APIs/Data Structures
Chrono entities visible in this file: `std::chrono::weekday`, `std::chrono::days`. The file documents or targets these declarations: `class weekday;`; `constexpr weekday operator-(const weekday& x, const days& y) noexcept;`; `Returns: x + -y.`; `constexpr days operator-(const weekday& x, const weekday& y) noexcept;`; `Returns: If x.ok() == true and y.ok() == true, returns a value d in the range`. It relies on libc++ test macros such as `ASSERT_NOEXCEPT` and `ASSERT_SAME_TYPE` to encode ABI/API expectations directly in the test.

## Control Flow
The test first establishes expression properties such as `noexcept` and exact return type. It then uses `static_assert` blocks for constexpr-observable values, so regressions fail during compilation. Runtime loops sweep representative ranges and compare each constructed result through observer APIs. Plain `assert` calls cover the cases that are easier to express as runtime iteration or stream-string checks.

## Dependencies
Standard headers: `<chrono>`, `<cassert>`, `<type_traits>`, `<utility>`. Local libc++ test dependency: `test_macros.h`. Lit directives: `UNSUPPORTED: c++03, c++11, c++14, c++17`.

## Integration Points
The test integrates with the libc++ `<chrono>` calendar conformance suite under `sources/llvm-project/libcxx/test/std/time/time.cal/time.cal.weekday/time.cal.weekday.nonmembers` and protects the implementation contract for `std::chrono::weekday`.

## Risks
Key risks covered or exposed: weekday normalization between C encoding (`0` for Sunday) and ISO encoding (`7` for Sunday) can hide off-by-one errors; day validity depends on month and leap-year context, especially around last-day conversions.

## Test/Build Signals
This is a libc++ lit test with `UNSUPPORTED: c++03, c++11, c++14, c++17`, so it is intended for C++20-and-newer chrono calendar support. The `.pass.cpp` suffix means the file should compile, link, and run with all assertions passing. Observed assertion/test signals: 1 static_assert, 4 assert, 2 ASSERT_NOEXCEPT, 2 ASSERT_SAME_TYPE, 4 for-loops. Value coverage signals: valid weekdays 0..6.
