# Research: sources/gcc/libstdc++-v3/testsuite/28_regex/regression.cc

## Purpose
This smoke-style regression file exercises a small representative slice of the regex library to ensure broad functionality remains wired up after internal changes. It is intentionally general and serves as a lightweight tripwire for previously observed failures.

## Important APIs/Data Structures
The exercised regex entry points are `basic_regex`. Observed result-holder types include `match`. Important option or flag objects include `regex_constants::basic`, `regex_constants::grep`, `regex_constants::icase`, `regex_constants::match_not_eow`, and `regex_constants::match_not_bow`. The implementation surface comes in through `<testsuite_hooks.h>` and `<testsuite_regex.h>`.

## Control Flow
The main body is split across `test01()`, `test02()`, `test03()`, `test04()`, `test05()`, `test06()`, and `test07()` before `main()` invokes them. Runtime success is expressed through 15 `VERIFY` checks that inspect matches, captures, iterator state, or exception codes.

## Dependencies
It depends on `<regex>` plus the libstdc++ testsuite harness headers `<testsuite_regex.h>`. The grammar or option context is basic. Build prerequisites are encoded by DejaGNU directives such as `// { dg-do run { target c++11 }` and `// { dg-timeout-factor 2 }`.

## Integration Points
The test exercises the public `<regex>` API exactly as application code would, so it acts as a direct regression barrier for libstdc++'s front-door regex behavior. Its checks also complement parser-only or traits-only tests by validating the integrated end-to-end path.

## Risks
Coverage is intentionally narrow: each file targets a small grammar, type, or defect pattern, so unrelated engine paths can still regress without tripping this exact test.

## Test/Build Signals
The primary signal is `run` success under the DejaGNU directives attached to the file. At runtime the harness expects 15 `VERIFY` predicates to hold. Passing means the regression covered by `PR libstdc++/67362`, `PR libstdc++/77356`, `PR libstdc++/78236`, and `PR libstdc++/71500` remains fixed.
