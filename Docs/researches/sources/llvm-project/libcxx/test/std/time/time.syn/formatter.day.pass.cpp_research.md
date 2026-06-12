# Research: sources/llvm-project/libcxx/test/std/time/time.syn/formatter.day.pass.cpp
## Purpose
This file is a runtime/constexpr conformance test for chrono formatting specializations std::format chrono formatter behavior. It validates formatted text, chrono-specific format specifiers, localization behavior, and character-type coverage for the formatter specialization under test.
The file-level specification comments identify the tested contract as: `<chrono>`; `template<class charT> struct formatter<chrono::day, charT>;`; `Non localized output using C-locale`.

## Important APIs/Data Structures
- Chrono/API names visible in the source: `formatter<chrono::day, charT>`, `chrono literal suffix d`.
- Types, aliases, or fixtures used/declared: `charT`, `formatter`, `CharT`, `std::chrono::day`.
- The test uses libc++ conformance idioms such as `assert`, `static_assert`, and small helper templates to bind expected result types and values to the standard wording.

## Control Flow
- Helper routines/templates in this file: `test_no_chrono_specs`, `test_valid_values`, `test`.
- `main` creates chrono objects, performs the operation under test, and validates the result with `assert`, `static_assert`, or formatter test helpers.
- Formatter checks route expected and actual output through the shared `check` helper for both narrow and wide character instantiations where present.

## Dependencies
- Headers included directly: `<chrono>`, `<format>`, `<cassert>`, `<concepts>`, `<locale>`, `<iostream>`, `<type_traits>`, `"formatter_tests.h"`, `"make_string.h"`, `"platform_support.h" // locale name macros`, `"string_literal.h"`, `"test_macros.h"`.
- Local test support is part of the dependency surface: `"formatter_tests.h"`, `"make_string.h"`, `"platform_support.h" // locale name macros`, `"string_literal.h"`, `"test_macros.h"`.
- Lit configuration directives: `UNSUPPORTED: c++03, c++11, c++14, c++17`; `UNSUPPORTED: no-localization`; `UNSUPPORTED: GCC-ALWAYS_INLINE-FIXME`; `XFAIL: availability-fp_to_chars-missing`; `XFAIL: msvc`; `REQUIRES: locale.fr_FR.UTF-8`; `REQUIRES: locale.ja_JP.UTF-8`.
- The formatter tests also depend on installed locales and the libc++ formatting test utilities, so missing locale support changes test availability rather than API semantics.

## Integration Points
- Belongs to the libc++ `std/time` conformance suite and exercises the public `<chrono>` contract for chrono formatting specializations.
- Integrates with the normal libc++ lit/pass pipeline: the source must compile, link, run, and return zero with all assertions enabled.
- Uses `test_macros.h` to normalize assertions, standard-version gates, noexcept checks, and vendor portability details.
- Uses shared formatter harness helpers so expected strings are checked consistently across `char` and `wchar_t`-style paths.

## Risks
- Arithmetic and conversion tests can miss overflow, rounding-tie, or signedness edge cases if future changes only preserve the sampled examples.
- Formatter behavior is sensitive to locale data, Unicode micro sign availability, floating-point formatting support, and platform-specific time-zone/file-clock assumptions.
- Standard-mode and lit feature guards must stay aligned with the API availability; an incorrect guard can hide a real regression or run an invalid test mode.

## Test/Build Signals
- Expected build signal: compile and run successfully as a `.pass.cpp` libc++ test, returning `0`.
- Lit directives constrain execution: `UNSUPPORTED: c++03, c++11, c++14, c++17`; `UNSUPPORTED: no-localization`; `UNSUPPORTED: GCC-ALWAYS_INLINE-FIXME`; `XFAIL: availability-fp_to_chars-missing`; `XFAIL: msvc`; `REQUIRES: locale.fr_FR.UTF-8`; ...
- Contains 14 extracted assertion/check signal(s), including: `check(SV("01"), SV("{}"), 1d);`; `check(SV("*01*"), SV("{:*^4}"), 1d);`; `check(SV("*01"), SV("{:*>3}"), 1d);`; `check(SV("00 is not a valid day"), SV("{}"), 0d);`.

## Source Evidence
- Spec/comment evidence: `<chrono>`
- Spec/comment evidence: `template<class charT> struct formatter<chrono::day, charT>;`
- Spec/comment evidence: `Non localized output using C-locale`
- Assertion evidence: `check(SV("01"), SV("{}"), 1d);`
- Assertion evidence: `check(SV("*01*"), SV("{:*^4}"), 1d);`
