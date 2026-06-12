# Research: sources/gcc/libstdc++-v3/testsuite/28_regex/algorithms/regex_search/ecma/flags.cc

## Purpose
This run-time regex_search algorithm checks partial-match search behavior, including assertions, match flags, or negative diagnostics depending on the file. It guards the search entry points that stop short of whole-string matching and therefore exercise a different slice of the regex engine than `regex_match`. It tracks `PR libstdc++/63920`.

## Important APIs/Data Structures
The exercised regex entry points are `regex_search`, `cmatch`, and `flags`. Observed result-holder types include `cmatch` and `match`. Important option or flag objects include `regex_constants::ECMAScript`, `regex_constants::nosubs`, `regex_constants::match_not_bol`, `regex_constants::match_not_eol`, `regex_constants::match_not_bow`, and `regex_constants::match_not_eow`. The implementation surface comes in through `<regex>`, `<testsuite_hooks.h>`, and `<testsuite_regex.h>`.

## Control Flow
The main body is split across `test01()` before `main()` invokes them. Runtime success is expressed through 22 `VERIFY` checks that inspect matches, captures, iterator state, or exception codes.

## Dependencies
It depends on `<regex>` plus the libstdc++ testsuite harness headers `<testsuite_hooks.h>` and `<testsuite_regex.h>`. The grammar or option context is ECMAScript. Build prerequisites are encoded by DejaGNU directives such as `// { dg-do run { target c++11 }` and `// { dg-timeout-factor 2 }`.

## Integration Points
The test exercises the public `<regex>` API exactly as application code would, so it acts as a direct regression barrier for libstdc++'s front-door regex behavior. Its checks also complement parser-only or traits-only tests by validating the integrated end-to-end path.

## Risks
Coverage is intentionally narrow: each file targets a small grammar, type, or defect pattern, so unrelated engine paths can still regress without tripping this exact test.

## Test/Build Signals
The primary signal is `run` success under the DejaGNU directives attached to the file. At runtime the harness expects 22 `VERIFY` predicates to hold. Passing means the regression covered by `PR libstdc++/63920` remains fixed.
