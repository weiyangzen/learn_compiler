# Research: sources/gcc/libstdc++-v3/testsuite/22_locale/collate/compare/wchar_t/wrapped_locale.cc

## Purpose
This file is a locale-wrapper driver for `collate/compare/wchar_t`. It aggregates sibling tests and forces execution under a chosen locale name so locale-sensitive assertions can run without duplicating harness logic in every test body.
Context note: source comment identifies the target as `22.2.4.1.1 collate members`.

## Important APIs/Data Structures
- Data structures / local types: the file is lightweight and mainly uses stack-local locale objects, facet references, or compile-time declarations instead of custom containers.

## Control Flow
Includes sibling test translation units `1.cc, 2.cc` after renaming their `main` functions, stores callbacks `test01, test02`, and dispatches them through `run_tests_wrapped_locale` under locale `ja_JP.eucJP`.

## Dependencies
- Headers: `testsuite_hooks.h`, `1.cc`, `2.cc`
- Named locale prerequisites: ja_JP.eucJP, en_US.ISO8859-1, fr_FR.ISO8859-15, de_DE.ISO8859-15.
- Iconv prerequisites: ISO8859-1.
- Locale values exercised in the body: ja_JP.eucJP.
- Depends on libstdc++ testsuite support from `testsuite_hooks.h` for `VERIFY` and, in wrapper files, callback helpers such as `func_callback` and `run_tests_wrapped_*`.

## Integration Points
- Integrates sibling tests into one executable by renaming their `main` functions before inclusion.
- Bridges file-local test functions into the shared testsuite callback runner so the same assertions can be executed under an adjusted environment or locale selection strategy.

## Risks
- Environment sensitivity: the test is only meaningful when the named locales exist on the host system; missing locales turn this into skipped coverage.
- Encoding sensitivity: regressions can depend on charset conversion support, endianness expectations, or platform codecvt behavior.
- Because the wrapper reuses sibling translation units by inclusion, accidental symbol collisions or changed sibling test names would break the driver structure.
- Portability risk is already acknowledged by the target-specific XFAIL metadata, which means one implementation path is known to diverge.

## Test/Build Signals
- dg directives: // { dg-do run }; // { dg-xfail-if "" { "*-*-hpux11.23" } } */; // { dg-options "-finput-charset=ISO8859-1" }; // { dg-require-iconv "ISO8859-1" }; // { dg-require-namedlocale "ja_JP.eucJP" }; // { dg-require-namedlocale "en_US.ISO8859-1" }; // { dg-require-namedlocale "fr_FR.ISO8859-15" }; // { dg-require-namedlocale "de_DE.ISO8859-15" }
- Contains target-specific expected-failure metadata, so one platform divergence is already known and documented.
