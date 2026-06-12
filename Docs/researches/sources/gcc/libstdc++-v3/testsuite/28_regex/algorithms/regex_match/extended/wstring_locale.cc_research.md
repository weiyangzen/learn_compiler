# Research: sources/gcc/libstdc++-v3/testsuite/28_regex/algorithms/regex_match/extended/wstring_locale.cc

## Purpose
This run-time regex_match algorithm checks full-sequence matching under extended for narrow-character input. It focuses on whether the engine accepts the intended token shapes and reports the expected whole-match and submatch state.

## Important APIs/Data Structures
The exercised regex entry points are `regex_match`, `wsmatch`, `assign`, and `imbue`. Observed result-holder types include `std::wsmatch`. The implementation surface comes in through `<regex>`, `<testsuite_hooks.h>`, and `<testsuite_regex.h>`.

## Control Flow
The main body is split across `test01()` before `main()` invokes them. Runtime success is expressed through 1 `VERIFY` checks that inspect matches, captures, iterator state, or exception codes.

## Dependencies
It depends on `<regex>` plus the libstdc++ testsuite harness headers `<testsuite_hooks.h>` and `<testsuite_regex.h>`. The grammar or option context is extended. Build prerequisites are encoded by DejaGNU directives such as `// { dg-do run { target c++11 }`, `// { dg-require-namedlocale "de_DE.UTF-8" }`, and `// { dg-timeout-factor 3 }`. Locale-aware cases also depend on the host providing the requested locale categories and character classification tables.

## Integration Points
The test exercises the public `<regex>` API exactly as application code would, so it acts as a direct regression barrier for libstdc++'s front-door regex behavior. Its checks also complement parser-only or traits-only tests by validating the integrated end-to-end path.

## Risks
Coverage is intentionally narrow: each file targets a small grammar, type, or defect pattern, so unrelated engine paths can still regress without tripping this exact test. Locale-sensitive and wide-character cases can be host-dependent, especially when the required locale is missing or the platform's character tables behave differently.

## Test/Build Signals
The primary signal is `run` success under the DejaGNU directives attached to the file. At runtime the harness expects 1 `VERIFY` predicates to hold.
