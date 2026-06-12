# Research: sources/llvm-project/libcxx/test/std/time/time.hms/hhmmss.verify.cpp
## Purpose
This file is a negative compile-time conformance test for std::chrono::hh_mm_ss and 12/24-hour helpers time.hms. It intentionally forms invalid uses and relies on libc++'s compile-fail or verify harness to prove the constrained chrono API rejects them.
The file-level specification comments identify the tested contract as: `<chrono>`; `template <class Duration> class hh_mm_ss;`; `If Duration is not an instance of duration, the program is ill-formed.`.

## Important APIs/Data Structures
- Chrono/API names visible in the source: `std::chrono::hh_mm_ss<void>`, `std::chrono::duration`, `std::chrono::hh_mm_ss<int>`, `std::chrono::hh_mm_ss<std::string>`, `std::chrono::hh_mm_ss<A>`, `hh_mm_ss`, `duration`.
- Types, aliases, or fixtures used/declared: `Duration`, `hh_mm_ss`, `A`, `std::chrono::duration`, `std::chrono::hh_mm_ss`.
- The test uses libc++ conformance idioms such as `assert`, `static_assert`, and small helper templates to bind expected result types and values to the standard wording.

## Control Flow
- The translation unit includes `<chrono>` and instantiates or calls the constrained API with invalid template arguments, clocks, durations, or representation types.
- Inline `expected-error` annotations document the diagnostics that the verify runner must observe.

## Dependencies
- Headers included directly: `<chrono>`, `<string>`, `<cassert>`, `"test_macros.h"`.
- Local test support is part of the dependency surface: `"test_macros.h"`.
- Lit configuration directives: `UNSUPPORTED: c++03, c++11, c++14, c++17`.

## Integration Points
- Belongs to the libc++ `std/time` conformance suite and exercises the public `<chrono>` contract for std::chrono::hh_mm_ss and 12/24-hour helpers.
- Integrates with negative-testing infrastructure: the expected result is rejection at compile time, not an executable binary.
- Uses `test_macros.h` to normalize assertions, standard-version gates, noexcept checks, and vendor portability details.

## Risks
- The main risk is false acceptance: if SFINAE/constraints loosen, this file may compile and only the negative harness will catch the regression.
- Diagnostic text matching can be brittle when implementation wording changes, even if the semantic rejection remains correct.
- Standard-mode and lit feature guards must stay aligned with the API availability; an incorrect guard can hide a real regression or run an invalid test mode.

## Test/Build Signals
- Expected build signal: the Clang verify-style diagnostics match the inline `expected-error` annotations.
- Lit directives constrain execution: `UNSUPPORTED: c++03, c++11, c++14, c++17`.
- Contains 4 extracted assertion/check signal(s), including: `std::chrono::hh_mm_ss<void> h0;        // expected-error-re@*:* {{static assertion failed{{.*}}template parameter of hh_`; `std::chrono::hh_mm_ss<int> h1;         // expected-error-re@*:* {{static assertion failed{{.*}}template parameter of hh_`; `std::chrono::hh_mm_ss<std::string> h2; // expected-error-re@*:* {{static assertion failed{{.*}}template parameter of hh_`; `std::chrono::hh_mm_ss<A> h3;           // expected-error-re@*:* {{static assertion failed{{.*}}template parameter of hh_`.

## Source Evidence
- Spec/comment evidence: `<chrono>`
- Spec/comment evidence: `template <class Duration> class hh_mm_ss;`
- Spec/comment evidence: `If Duration is not an instance of duration, the program is ill-formed.`
- Assertion evidence: `std::chrono::hh_mm_ss<void> h0;        // expected-error-re@*:* {{static assertion failed{{.*}}template parameter of hh_mm_ss must be a std::chrono::duration}}`
- Assertion evidence: `std::chrono::hh_mm_ss<int> h1;         // expected-error-re@*:* {{static assertion failed{{.*}}template parameter of hh_mm_ss must be a std::chrono::duration}}`
