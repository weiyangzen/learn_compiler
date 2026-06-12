# Research: sources/gcc/libstdc++-v3/testsuite/20_util/shared_ptr/modifiers/swap_neg.cc

## Purpose
Targets `shared_ptr` modifier APIs such as `reset` and `swap`, including negative tests for forbidden overloads or cv-qualified misuse. This is intentionally a rejection test, so preserving overload exclusion or deleted-operation diagnostics is the goal.

## Important APIs and Data Structures
Key APIs used: `std::shared_ptr<A>`. Local data structures and fixtures: `A`.

## Control Flow
Execution is split into helper test functions `test01`, each isolating one scenario before `main` runs them in order. This is a negative compile test: the interesting path is that a forbidden call is formed and DejaGNU checks for the expected diagnostic rather than successful execution.

## Dependencies
Standard headers: `<memory>`. Testsuite helpers: `testsuite_hooks.h`.

## Integration Points
Integrates with libstdc++ `shared_ptr`/`weak_ptr` implementation details indirectly through the public API and regression-focused coverage for control-block behavior. Uses the libstdc++ testsuite assertion layer instead of ad-hoc error reporting, so it plugs cleanly into the project’s existing DejaGNU runner.

## Risks
Diagnostic matching can be brittle if wording changes, although these files usually keep the checks broad enough to survive routine compiler message churn. Expected-failure annotations and targeted diagnostics encode compiler/library assumptions that may need adjustment when the implementation evolves.

## Test and Build Signals
DejaGNU directives: `// { dg-do compile { target c++11 } }`; `// { dg-require-effective-target hosted }`; `p1.swap(p2);   // { dg-error "discards qualifiers" }`. This is an expected-failure compile test; the build is considered correct only if the specified bad construct is rejected. `testsuite_hooks.h` provides `VERIFY`, which is the dominant runtime assertion mechanism in this file.
