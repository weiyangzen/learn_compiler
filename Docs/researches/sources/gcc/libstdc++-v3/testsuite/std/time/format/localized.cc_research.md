# Research: sources/gcc/libstdc++-v3/testsuite/std/time/format/localized.cc

## Purpose
- This file is a targeted libstdc++ testsuite case that preserves a narrow standard-library behavior using either runtime `VERIFY` checks or compile-time assertions.

## Important APIs/Data Structures
- The dominant APIs are chrono-aware `std::format`, `std::vformat`, or formatter specializations that interpret chrono conversion specifiers.
- A custom `std::time_put` facet is used to prove that locale-driven chrono formatting passes through standard localization hooks instead of bypassing them.
- Local entrypoints or grouped test helpers include `test_ru, test_es, test_fr, test_en, test_locale_imbued, main`.
- Local support types include `TimePut`.
- Runtime checking is driven by the testsuite `VERIFY` macro, with 6 explicit assertion(s) in this file.

## Control Flow
- Execution is partitioned into named helper functions (`test_ru, test_es, test_fr, test_en, test_locale_imbued`), and `main` dispatches them in source order to keep each semantic area isolated.
- Loops are used to sweep tables of values, format specifiers, locales, or month/day ranges, which broadens coverage without introducing separate helper files.
- Exceptional control paths are part of the intended behavior: the test deliberately triggers `format_error`, timezone exceptions, or rejected parses and validates the resulting failure state.

## Dependencies
- Direct includes are `<chrono>`, `<format>`, `<locale>`, `<stdio.h>`, `<testsuite_hooks.h>`.
- Runtime cases depend on `testsuite_hooks.h` for the `VERIFY` oracle and standard testsuite failure reporting.
- Build gating is driven by DejaGnu requirements such as `// { dg-require-namedlocale "es_ES.ISO8859-1" }`, `// { dg-require-namedlocale "fr_FR.ISO8859-1" }`, `// { dg-require-namedlocale "en_US.ISO8859-1" }`, `// { dg-require-namedlocale "en_US.ISO8859-15" }` ....

## Integration Points
- These tests bind together chrono calendar types, clocks, formatting/parsing, and optional tzdb support, so they exercise cross-header integration rather than isolated value types.
- Locale-sensitive cases verify that chrono formatting honors C and C++ locale state, custom facets, and execution-charset conversion rather than hardcoding ASCII-only output paths.
- The file is part of the executable testsuite path, so it also checks linkability and runtime behavior under the target gates encoded by DejaGnu.

## Risks
- Chrono formatting and parsing are exposed to locale data, time-zone database contents, leap-second tables, and implementation-specific epoch choices, so some expectations are intentionally libstdc++-specific.
- Runtime tests use focused input sets, so they are good regression tripwires but not exhaustive proofs of behavior across all locales, dates, or vector widths.

## Test/Build Signals
- DejaGnu directives include `// { dg-do run { target c++20 } }`, `// { dg-require-namedlocale "es_ES.ISO8859-1" }`, `// { dg-require-namedlocale "fr_FR.ISO8859-1" }`, `// { dg-require-namedlocale "en_US.ISO8859-1" }`, `// { dg-require-namedlocale "en_US.ISO8859-15" }`, `// { dg-require-namedlocale "en_US.UTF-8" }`.
- The runtime oracle contains 6 `VERIFY` assertion(s).
- A `main` function is present, so passing the test requires successful compile, link, and execution under the active target filters.
