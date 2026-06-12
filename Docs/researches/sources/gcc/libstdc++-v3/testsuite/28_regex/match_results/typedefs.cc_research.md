# Research: sources/gcc/libstdc++-v3/testsuite/28_regex/match_results/typedefs.cc

## Purpose
This test focuses on the container-like object returned by regex operations, checking formatting, allocator aliases, swapping, bounds behavior, or type traits depending on the file. It is meant to keep result storage and result presentation correct even when the engine itself matched successfully.

## Important APIs/Data Structures
The exercised regex entry points are `match_results`, `sub_match`, and `value`. Observed result-holder types include `std::match` and `std::sub_match<char*>`. The implementation surface comes in through `<regex>`.

## Control Flow
The main body is split across `test01()` before `main()` invokes them. Compile-time validation adds 6 `static_assert` checks for traits, aliases, or feature-test properties.

## Dependencies
It depends on `<regex>` plus the libstdc++ testsuite harness headers `<regex>`. The grammar or option context is standard regex grammar coverage. Build prerequisites are encoded by DejaGNU directives such as `// { dg-do compile { target c++11 }` and `// { dg-timeout-factor 2 }`.

## Integration Points
This test covers the supporting types that bridge the regex engine into the rest of the STL: iterators, proxy views, allocators, and formatting helpers. Those integration points are what generic library code and application code consume after the engine has produced a match.

## Risks
Coverage is intentionally narrow: each file targets a small grammar, type, or defect pattern, so unrelated engine paths can still regress without tripping this exact test. Compile-only or link-only coverage cannot confirm runtime execution paths such as backtracking or submatch storage.

## Test/Build Signals
The primary signal is `compile` success under the DejaGNU directives attached to the file. Compile-time files also require 6 `static_assert` checks to pass. Passing means the regression covered by `DR 2306` remains fixed.
