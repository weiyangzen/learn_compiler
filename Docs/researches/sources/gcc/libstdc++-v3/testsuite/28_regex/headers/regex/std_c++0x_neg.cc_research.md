# Research: sources/gcc/libstdc++-v3/testsuite/28_regex/headers/regex/std_c++0x_neg.cc

## Purpose
This negative header test ensures `<regex>` is not silently available in a pre-C++11 language mode where the facility should be rejected. The purpose is to verify front-end gating and diagnostics, not runtime behavior.

## Important APIs/Data Structures
The implementation surface comes in through `<regex>`.

## Control Flow
The file relies on a compile-time failure path: the source is compiled far enough to trigger the intended deleted-function, unsupported-mode, or invalid-pattern diagnostic, and success means the expected error is emitted. Any runtime entry points present are incidental; the decisive signal is the `dg-error` expectation count of 1.

## Dependencies
It depends on `<regex>` plus the libstdc++ testsuite harness headers `<regex>`. The grammar or option context is standard regex grammar coverage. Build prerequisites are encoded by DejaGNU directives such as `// { dg-options "-std=gnu++98" }`, `// { dg-do compile { target c++98_only }`, `// { dg-timeout-factor 2 }`, and `
// { dg-error "ISO C.. 2011" "" { target *-*-* }`.

## Integration Points
The test exercises the public `<regex>` API exactly as application code would, so it acts as a direct regression barrier for libstdc++'s front-door regex behavior. Its checks also complement parser-only or traits-only tests by validating the integrated end-to-end path.

## Risks
Coverage is intentionally narrow: each file targets a small grammar, type, or defect pattern, so unrelated engine paths can still regress without tripping this exact test. Negative tests are brittle with respect to diagnostic wording and line-number churn, so refactors can require directive updates even when semantics stay correct. Compile-only or link-only coverage cannot confirm runtime execution paths such as backtracking or submatch storage.

## Test/Build Signals
The primary signal is `compile` success under the DejaGNU directives attached to the file. For negative coverage the build must emit the expected `dg-error` diagnostics 1 time(s).
