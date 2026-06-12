# Research: sources/gcc/libstdc++-v3/testsuite/22_locale/locale/cons/names.cc

## Purpose
This file is part of the libstdc++ locale testsuite. It targets `locale/cons/names.cc` and uses the DejaGnu harness plus local assertions to validate a narrow piece of locale functionality.
Context note: source comment identifies the target as `Bug libstdc++/108323 - combine does not change the locale name`.

## Important APIs/Data Structures
- APIs: std::locale::classic(); std::locale::combine<Facet>(other); std::use_facet<Facet>(locale); VERIFY(...) test assertions from testsuite_hooks.h.
- Data structures / local types: the file is mostly procedural and centers on test helpers `test_pr108323`, `test_lwg2295`, `test_lwg3676` plus stack-local strings, locale objects, or mask buffers used to drive assertions.

## Control Flow
The translation unit defines `test_pr108323`, `test_lwg2295`, `test_lwg3676` and `main` executes them in sequence. Inside those helpers, the code constructs locales or facets, performs a focused series of `VERIFY` assertions, and exits on the first logical regression signaled by the testsuite harness.

## Dependencies
- Headers: `locale`, `testsuite_hooks.h`
- Depends on libstdc++ testsuite support from `testsuite_hooks.h` for `VERIFY` and, in wrapper files, callback helpers such as `func_callback` and `run_tests_wrapped_*`.

## Integration Points
- Integrates with the libstdc++ DejaGnu testsuite as a focused regression or conformance probe for one locale subfeature.

## Risks
- The test is narrow and assertion-driven, but it still depends on stable facet semantics and can miss issues that require larger integration scenarios.

## Test/Build Signals
- dg directives: // { dg-do run }
