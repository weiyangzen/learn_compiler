# Research: sources/gcc/libstdc++-v3/testsuite/28_regex/sub_match/compare_c++20.cc

## Purpose
This file checks the semantics of `std::sub_match`, including conversions, comparison ordering, embedded-NUL handling, length reporting, or typedef exposure. It protects the small proxy objects that users inspect after a successful match.

## Important APIs/Data Structures
The exercised regex entry points are `sub_match`. Observed result-holder types include `match` and `std::sub_match<bidirectional_iterator_wrapper<const char>`. The implementation surface comes in through `<regex>`, `<testsuite_hooks.h>`, and `<testsuite_iterators.h>`.

## Control Flow
The main body is split across `test01()`, `test02()`, and `test03()` before `main()` invokes them. Runtime success is expressed through 234 `VERIFY` checks that inspect matches, captures, iterator state, or exception codes.

## Dependencies
It depends on `<regex>` plus the libstdc++ testsuite harness headers `<testsuite_hooks.h>` and `<testsuite_iterators.h>`. The grammar or option context is basic. Build prerequisites are encoded by DejaGNU directives such as `
// { dg-do run { target c++20 }` and `// { dg-timeout-factor 2 }`.

## Integration Points
This test covers the supporting types that bridge the regex engine into the rest of the STL: iterators, proxy views, allocators, and formatting helpers. Those integration points are what generic library code and application code consume after the engine has produced a match.

## Risks
Coverage is intentionally narrow: each file targets a small grammar, type, or defect pattern, so unrelated engine paths can still regress without tripping this exact test.

## Test/Build Signals
The primary signal is `run` success under the DejaGNU directives attached to the file. At runtime the harness expects 234 `VERIFY` predicates to hold.
