# Research: sources/gcc/libstdc++-v3/testsuite/28_regex/match_results/out_of_range_submatches.cc

## Purpose
This test focuses on the container-like object returned by regex operations, checking formatting, allocator aliases, swapping, bounds behavior, or type traits depending on the file. It is meant to keep result storage and result presentation correct even when the engine itself matched successfully.

## Important APIs/Data Structures
The exercised regex entry points are `match_results` and `cmatch`. Observed result-holder types include `std::cmatch`, `match`, and `std::match`. The implementation surface comes in through `<regex>`, `<testsuite_hooks.h>`, and `<testsuite_regex.h>`.

## Control Flow
The main body is split across `test01()` and `test02()` before `main()` invokes them. Runtime success is expressed through 13 `VERIFY` checks that inspect matches, captures, iterator state, or exception codes. Looping is used to walk multiple grammar cases, iterator positions, or regression permutations with the same harness.

## Dependencies
It depends on `<regex>` plus the libstdc++ testsuite harness headers `<testsuite_hooks.h>` and `<testsuite_regex.h>`. The grammar or option context is standard regex grammar coverage. Build prerequisites are encoded by DejaGNU directives such as `// { dg-do run { target c++11 }` and `// { dg-timeout-factor 2 }`.

## Integration Points
This test covers the supporting types that bridge the regex engine into the rest of the STL: iterators, proxy views, allocators, and formatting helpers. Those integration points are what generic library code and application code consume after the engine has produced a match.

## Risks
Coverage is intentionally narrow: each file targets a small grammar, type, or defect pattern, so unrelated engine paths can still regress without tripping this exact test.

## Test/Build Signals
The primary signal is `run` success under the DejaGNU directives attached to the file. At runtime the harness expects 13 `VERIFY` predicates to hold. Passing means the regression covered by `libstdc++/64441` and `libstdc++/64781` remains fixed.
