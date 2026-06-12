# Research: sources/gcc/libstdc++-v3/testsuite/21_strings/basic_string/numeric_conversions/wchar_t/to_wstring_float.cc

## Purpose
Deep runtime coverage for floating-point stringification, including locale sensitivity, feature-test macro expectations, extreme values, infinities, NaNs, and null terminator preservation.

## Important APIs/Data Structures
- String-based numeric conversion entry points from `<string>`
- Reference output generation via `snprintf` or `std::format`, depending on language mode and feature macros
- Locale-sensitive execution using `std::locale::global` and the testsuite `ISO_8859` helper
- Boundary values sourced from `std::numeric_limits`

## Control Flow
- Helper functions compute a canonical expected string representation, then `test01` checks a few standard examples while `test02` sweeps many floating-point values under both classic and German locales.

## Dependencies
- `<format>` when the post-P2587 `to_string` contract is compared against `std::format`
- `<locale>` for locale/facet installation and locale-sensitive formatting checks
- `<testsuite_hooks.h>` for `VERIFY` and the libstdc++ testsuite harness
- DejaGnu directives embedded in comments control language mode, target requirements, or expected diagnostics/assembly scans

## Integration Points
- Connects `<string>` conversion helpers to lower-level parsing/formatting facilities such as `strto*`, `wcsto*`, `snprintf`, `std::format`, locale, and `errno` handling.

## Risks
- Numeric conversion behaviour varies with language mode, feature-test macro level, and sometimes locale/CRT formatting quirks, so these tests encode several conditional expectations.
- Long-double cases already acknowledge some platform-specific breakage through dg-xfail directives.

## Test/Build Signals
- DejaGnu mode/target signals: dg-do run { target c++11; dg-require-namedlocale "de_DE.ISO8859-15"; dg-require-string-conversions ""
- Runtime assertions: 15 `VERIFY` checks in the source file
- Successful execution without triggering `VERIFY(false)` or unexpected exceptions is the primary runtime signal
