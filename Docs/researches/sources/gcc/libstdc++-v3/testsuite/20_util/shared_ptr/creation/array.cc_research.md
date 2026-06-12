# Research: sources/gcc/libstdc++-v3/testsuite/20_util/shared_ptr/creation/array.cc

## Purpose
Exercises `shared_ptr` creation helpers and direct creation paths, usually covering allocation strategy, array support, feature macros, or regression fixes. Array specialization behavior is a first-class concern in this testcase. The source doubles as a feature-detection contract for clients that gate code on standard macro values.

## Important APIs and Data Structures
Key APIs used: `std::shared_ptr<int[]>`, `std::shared_ptr<int[48]>`, `std::shared_ptr<int[][12]>`, `std::shared_ptr<int[4][5]>`, `std::make_shared<int[]>`, `std::make_shared<int[48]>`, `std::make_shared<int[][12]>`, `std::make_shared<int[4][5]>`, `std::make_shared<Addressed[][2]>`, `std::make_shared<Addressed[4][2]>`, `std::make_shared<int[2]>`, `std::make_shared<int[][3]>`. Local data structures and fixtures: `Alloc`, `Addressed`.

## Control Flow
Execution is split into helper test functions `test01`, `test02`, `test03`, `test04`, `test05`, each isolating one scenario before `main` runs them in order. Runtime assertions (`VERIFY` or `EXPECT_TRUE`) are the acceptance gate, so failures show up as test execution failures rather than compile diagnostics.

## Dependencies
Standard headers: `<memory>`, `<vector>`, `<cstdint>`. Testsuite helpers: `testsuite_hooks.h`.

## Integration Points
Integrates with libstdc++ `shared_ptr`/`weak_ptr` implementation details indirectly through the public API and regression-focused coverage for control-block behavior. Uses the libstdc++ testsuite assertion layer instead of ad-hoc error reporting, so it plugs cleanly into the project’s existing DejaGNU runner. Acts as a standards conformance gate for feature-test macros, which downstream users and conditional library code rely on for feature detection.

## Risks
Allocation-path tests can become stale if libstdc++ changes internal allocation strategy while preserving the external API contract.

## Test and Build Signals
DejaGNU directives: `// { dg-do run { target c++20 } }`; `// { dg-add-options no_pch }`. This is a runtime test, so success requires building and executing the produced binary without assertion failures. `testsuite_hooks.h` provides `VERIFY`, which is the dominant runtime assertion mechanism in this file.
