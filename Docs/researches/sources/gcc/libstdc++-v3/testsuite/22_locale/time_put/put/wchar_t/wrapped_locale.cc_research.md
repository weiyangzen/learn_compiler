# Research: sources/gcc/libstdc++-v3/testsuite/22_locale/time_put/put/wchar_t/wrapped_locale.cc

## Purpose
This file is a locale-wrapper driver for `time_put/put/wchar_t`. It aggregates sibling tests and forces execution under a chosen locale name so locale-sensitive assertions can run without duplicating harness logic in every test body.
Context note: source comment identifies the target as `22.2.4.1.1 collate members`.

## Important APIs/Data Structures
- Data structures / local types: the file is lightweight and mainly uses stack-local locale objects, facet references, or compile-time declarations instead of custom containers.

## Control Flow
Includes sibling test translation units `1.cc, 2.cc, 3.cc` after renaming their `main` functions, stores callbacks `test01, test02, test03, test04, test05, test06, test07, test08, test09, test10`, and dispatches them through `run_tests_wrapped_locale` under locale `ja_JP.eucJP`.

## Dependencies
- Headers: `testsuite_hooks.h`, `1.cc`, `2.cc`, `3.cc`, `4.cc`, `5.cc`, `6.cc`, `7.cc`, `8.cc`, `9.cc`
- Named locale prerequisites: de_DE.ISO8859-15, en_HK.ISO8859-1, es_ES.ISO8859-15, fr_FR.ISO8859-15, ja_JP.eucJP.
- Locale values exercised in the body: ja_JP.eucJP.
- Depends on libstdc++ testsuite support from `testsuite_hooks.h` for `VERIFY` and, in wrapper files, callback helpers such as `func_callback` and `run_tests_wrapped_*`.

## Integration Points
- Integrates sibling tests into one executable by renaming their `main` functions before inclusion.
- Bridges file-local test functions into the shared testsuite callback runner so the same assertions can be executed under an adjusted environment or locale selection strategy.

## Risks
- Environment sensitivity: the test is only meaningful when the named locales exist on the host system; missing locales turn this into skipped coverage.
- Because the wrapper reuses sibling translation units by inclusion, accidental symbol collisions or changed sibling test names would break the driver structure.

## Test/Build Signals
- dg directives: // { dg-require-namedlocale "de_DE.ISO8859-15" }; // { dg-require-namedlocale "en_HK.ISO8859-1" }; // { dg-require-namedlocale "es_ES.ISO8859-15" }; // { dg-require-namedlocale "fr_FR.ISO8859-15" }; // { dg-require-namedlocale "ja_JP.eucJP" }
