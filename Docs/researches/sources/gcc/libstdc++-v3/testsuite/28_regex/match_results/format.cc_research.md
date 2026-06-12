# Research: sources/gcc/libstdc++-v3/testsuite/28_regex/match_results/format.cc

## Purpose
This test focuses on the container-like object returned by regex operations, checking formatting, allocator aliases, swapping, bounds behavior, or type traits depending on the file. It is meant to keep result storage and result presentation correct even when the engine itself matched successfully.

## Important APIs/Data Structures
The exercised regex entry points are `regex_match`, `cmatch`, and `format`. Observed result-holder types include `cmatch`. Important option or flag objects include `regex_constants::format_sed`. The implementation surface comes in through `<regex>`, `<testsuite_hooks.h>`, and `<testsuite_regex.h>`.

## Control Flow
The main body is split across `test01()` and `test02()` before `main()` invokes them. Runtime success is expressed through 5 `VERIFY` checks that inspect matches, captures, iterator state, or exception codes.

## Dependencies
It depends on `<regex>` plus the libstdc++ testsuite harness headers `<testsuite_hooks.h>` and `<testsuite_regex.h>`. The grammar or option context is ECMAScript. Build prerequisites are encoded by DejaGNU directives such as `// { dg-do run { target c++11 }` and `// { dg-timeout-factor 2 }`.

## Integration Points
This test covers the supporting types that bridge the regex engine into the rest of the STL: iterators, proxy views, allocators, and formatting helpers. Those integration points are what generic library code and application code consume after the engine has produced a match.

## Risks
Coverage is intentionally narrow: each file targets a small grammar, type, or defect pattern, so unrelated engine paths can still regress without tripping this exact test.

## Test/Build Signals
The primary signal is `run` success under the DejaGNU directives attached to the file. At runtime the harness expects 5 `VERIFY` predicates to hold.
