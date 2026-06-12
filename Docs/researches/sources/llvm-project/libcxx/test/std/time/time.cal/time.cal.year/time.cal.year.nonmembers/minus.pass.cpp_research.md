# Research: sources/llvm-project/libcxx/test/std/time/time.cal/time.cal.year/time.cal.year.nonmembers/minus.pass.cpp

## Purpose
This libc++ conformance test validates the `minus arithmetic` surface of `std::chrono::year`. It combines compile-time checks with runtime assertions to ensure the C++20 calendar API preserves the observable values promised by the local standard-summary comments.

## Important APIs/Data Structures
Chrono entities visible in this file: `std::chrono::years`, `std::chrono::year`. The file documents or targets these declarations: `class year;`; `constexpr year operator-(const year& x, const years& y) noexcept;`; `Returns: x + -y.`; `constexpr years operator-(const year& x, const year& y) noexcept;`; `Returns: If x.ok() == true and y.ok() == true, returns a value m in the range`. It relies on libc++ test macros such as `ASSERT_NOEXCEPT` and `ASSERT_SAME_TYPE` to encode ABI/API expectations directly in the test.

## Control Flow
The test first establishes expression properties such as `noexcept` and exact return type. It then uses `static_assert` blocks for constexpr-observable values, so regressions fail during compilation. Runtime loops sweep representative ranges and compare each constructed result through observer APIs. Plain `assert` calls cover the cases that are easier to express as runtime iteration or stream-string checks.

## Dependencies
Standard headers: `<chrono>`, `<cassert>`, `<type_traits>`, `<utility>`. Local libc++ test dependency: `test_macros.h`. Lit directives: `UNSUPPORTED: c++03, c++11, c++14, c++17`.

## Integration Points
The test integrates with the libc++ `<chrono>` calendar conformance suite under `sources/llvm-project/libcxx/test/std/time/time.cal/time.cal.year/time.cal.year.nonmembers` and protects the implementation contract for `std::chrono::year`.

## Risks
Key risks covered or exposed: year range and leap-year boundaries must stay consistent with the standard calendar rules.

## Test/Build Signals
This is a libc++ lit test with `UNSUPPORTED: c++03, c++11, c++14, c++17`, so it is intended for C++20-and-newer chrono calendar support. The `.pass.cpp` suffix means the file should compile, link, and run with all assertions passing. Observed assertion/test signals: 1 static_assert, 2 assert, 2 ASSERT_NOEXCEPT, 2 ASSERT_SAME_TYPE, 1 for-loops. Value coverage signals: representative constexpr examples plus runtime loops where needed.
