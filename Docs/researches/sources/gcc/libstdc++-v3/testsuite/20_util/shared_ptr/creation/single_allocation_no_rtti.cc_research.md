# Research: sources/gcc/libstdc++-v3/testsuite/20_util/shared_ptr/creation/single_allocation_no_rtti.cc

## Purpose
Exercises `shared_ptr` creation helpers and direct creation paths, usually covering allocation strategy, array support, feature macros, or regression fixes. Allocator-aware behavior is part of the contract under test. The file also guards behavior when RTTI-dependent facilities are unavailable. It is specifically concerned with the one-allocation optimization traditionally associated with `make_shared`/`allocate_shared`.

## Important APIs and Data Structures
Key APIs used: `std::allocate_shared<int>`, `VERIFY`. Local data structures and fixtures: `Alloc`, `rebind`.

## Control Flow
Execution is split into helper test functions `test01`, each isolating one scenario before `main` runs them in order. Runtime assertions (`VERIFY` or `EXPECT_TRUE`) are the acceptance gate, so failures show up as test execution failures rather than compile diagnostics.

## Dependencies
Standard headers: `<memory>`. Testsuite helpers: `testsuite_hooks.h`.

## Integration Points
Integrates with libstdc++ `shared_ptr`/`weak_ptr` implementation details indirectly through the public API and regression-focused coverage for control-block behavior. Uses the libstdc++ testsuite assertion layer instead of ad-hoc error reporting, so it plugs cleanly into the project’s existing DejaGNU runner.

## Risks
Allocation-path tests can become stale if libstdc++ changes internal allocation strategy while preserving the external API contract.

## Test and Build Signals
DejaGNU directives: `// { dg-options "-fno-rtti" }`; `// { dg-do run { target c++11 } }`; `// { dg-require-effective-target hosted }`. This is a runtime test, so success requires building and executing the produced binary without assertion failures. `testsuite_hooks.h` provides `VERIFY`, which is the dominant runtime assertion mechanism in this file.
