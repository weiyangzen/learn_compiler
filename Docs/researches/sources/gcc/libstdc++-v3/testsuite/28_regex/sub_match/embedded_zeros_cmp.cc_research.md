# Research: sources/gcc/libstdc++-v3/testsuite/28_regex/sub_match/embedded_zeros_cmp.cc

## Purpose
This file checks the semantics of `std::sub_match`, including conversions, comparison ordering, embedded-NUL handling, length reporting, or typedef exposure. It protects the small proxy objects that users inspect after a successful match.

## Important APIs/Data Structures
The exercised regex entry points are `sub_match`. Observed result-holder types include `std::sub_match<value_type*>` and `match`. The implementation surface comes in through `<regex>`, `<string>`, and `<testsuite_hooks.h>`.

## Control Flow
The file uses a single direct `main()` or top-level static assertion path rather than multiple helper tests. Runtime success is expressed through 9 `VERIFY` checks that inspect matches, captures, iterator state, or exception codes.

## Dependencies
It depends on `<regex>` plus the libstdc++ testsuite harness headers `<string>` and `<testsuite_hooks.h>`. The grammar or option context is basic. Build prerequisites are encoded by DejaGNU directives such as `// { dg-do run { target c++11 }` and `// { dg-timeout-factor 2 }`.

## Integration Points
This test covers the supporting types that bridge the regex engine into the rest of the STL: iterators, proxy views, allocators, and formatting helpers. Those integration points are what generic library code and application code consume after the engine has produced a match.

## Risks
Coverage is intentionally narrow: each file targets a small grammar, type, or defect pattern, so unrelated engine paths can still regress without tripping this exact test.

## Test/Build Signals
The primary signal is `run` success under the DejaGNU directives attached to the file. At runtime the harness expects 9 `VERIFY` predicates to hold. Passing means the regression covered by `DR 2217` remains fixed.
