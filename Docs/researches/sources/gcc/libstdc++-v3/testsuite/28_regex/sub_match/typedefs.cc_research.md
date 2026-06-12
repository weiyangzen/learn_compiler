# Research: sources/gcc/libstdc++-v3/testsuite/28_regex/sub_match/typedefs.cc

## Purpose
This file checks the semantics of `std::sub_match`, including conversions, comparison ordering, embedded-NUL handling, length reporting, or typedef exposure. It protects the small proxy objects that users inspect after a successful match.

## Important APIs/Data Structures
The exercised regex entry points are `sub_match`. Observed result-holder types include `std::sub_match<char*>`. The implementation surface comes in through `<regex>`.

## Control Flow
The main body is split across `test01()` before `main()` invokes them.

## Dependencies
It depends on `<regex>` plus the libstdc++ testsuite harness headers `<regex>`. The grammar or option context is standard regex grammar coverage. Build prerequisites are encoded by DejaGNU directives such as `// { dg-do compile { target c++11 }` and `// { dg-timeout-factor 2 }`.

## Integration Points
This test covers the supporting types that bridge the regex engine into the rest of the STL: iterators, proxy views, allocators, and formatting helpers. Those integration points are what generic library code and application code consume after the engine has produced a match.

## Risks
Coverage is intentionally narrow: each file targets a small grammar, type, or defect pattern, so unrelated engine paths can still regress without tripping this exact test. Compile-only or link-only coverage cannot confirm runtime execution paths such as backtracking or submatch storage.

## Test/Build Signals
The primary signal is `compile` success under the DejaGNU directives attached to the file.
