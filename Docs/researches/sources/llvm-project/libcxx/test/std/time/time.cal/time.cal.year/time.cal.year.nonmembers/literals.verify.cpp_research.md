# Research: sources/llvm-project/libcxx/test/std/time/time.cal/time.cal.year/time.cal.year.nonmembers/literals.verify.cpp

## Purpose
This negative libc++ conformance test verifies that `year` literal support is not made available by an unqualified literal suffix. It intentionally expects a compile-time diagnostic, so its purpose is to guard namespace and literal-operator exposure rather than runtime calendar behavior.

## Important APIs/Data Structures
Chrono entities visible in this file: `std::chrono::year`. The file documents or targets these declarations: `class year;`; `constexpr year operator""y(unsigned long long y) noexcept;`. It relies on libc++ test macros such as `ASSERT_NOEXCEPT` and `ASSERT_SAME_TYPE` to encode ABI/API expectations directly in the test.

## Control Flow
The `main` body declares a `std::chrono::year` and attempts to initialize it with `1234y`; the `expected-error` annotation is the success condition for the verifier. No runtime path is expected.

## Dependencies
Standard headers: `<chrono>`, `<type_traits>`, `<cassert>`. Local libc++ test dependency: `test_macros.h`. Lit directives: `UNSUPPORTED: c++03, c++11, c++14, c++17`.

## Integration Points
The test integrates with the libc++ `<chrono>` calendar conformance suite under `sources/llvm-project/libcxx/test/std/time/time.cal/time.cal.year/time.cal.year.nonmembers` and protects the implementation contract for `std::chrono::year`.

## Risks
Key risks covered or exposed: year range and leap-year boundaries must stay consistent with the standard calendar rules; negative tests are sensitive to diagnostic wording and whether the expected-error pattern remains broad enough.

## Test/Build Signals
This is a libc++ lit test with `UNSUPPORTED: c++03, c++11, c++14, c++17`, so it is intended for C++20-and-newer chrono calendar support. The `.verify.cpp` suffix and `expected-error` marker mean success is a compiler-diagnostic match, not a linked executable run. Observed assertion/test signals: 1 expected-error. Value coverage signals: representative constexpr examples plus runtime loops where needed.
