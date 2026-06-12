# Research: sources/gcc/libstdc++-v3/testsuite/25_algorithms/stable_partition/constrained.cc

## Purpose
Exercises the C++20 ranges/constrained overload set for `stable_partition` across wrapped iterators or range adapters and validates the returned iterator/subrange contract. PR libstdc++/100795 - ranges::stable_partition should not use

## Important APIs/Data Structures
- Algorithm and concept surface: `stable_partition`, `ranges`, `all_of`, `none_of`, `rotate`, `equal`, `views`, `iterator_traits`.
- Key local types: `type`, `cat`.
- Testsuite helpers: `test_container`, `test_range`, `bidirectional_iterator_wrapper`.
- Headers in play: `<algorithm>`, `<ranges>`, `<testsuite_hooks.h>`, `<testsuite_iterators.h>`.
- Runtime assertions use `VERIFY` from the libstdc++ testsuite harness.
- Compile-time assertions use `static_assert`.

## Control Flow
- Defined routines: `test01`, `test02`, `test03`, `main`.
- A `main` entry point executes the helper routines and relies on `VERIFY` failures or abnormal termination to signal a regression.

## Dependencies
- DejaGnu directives: `{ dg-do run { target c++20 }`; `{ dg-require-effective-target hosted`.
- Direct includes: `<algorithm>`, `<ranges>`, `<testsuite_hooks.h>`, `<testsuite_iterators.h>`.
- The file depends on libstdc++ testsuite support headers for iterator wrappers, assertion macros, generated containers, or instrumented helper types.
- Ranges concepts and range-returning overloads are part of the dependency surface.

## Integration Points
- The testcase integrates with the public libstdc++ `<algorithm>` surface through `stable_partition` and related overloads, not private implementation details.
- Language-version gating ties the file to newer standard modes where ranges, constexpr algorithms, or freestanding macro support are expected.

## Risks
- Constraint or sentinel regressions can disable valid overloads or select the wrong one for a specific iterator category.

## Test/Build Signals
- Build/run mode is specified by: `{ dg-do run { target c++20 }`; `{ dg-require-effective-target hosted`.
- Success at runtime is expressed through `VERIFY` assertions.
- Success at compile time is expressed through `static_assert`.
- Additional DejaGnu options/requirements constrain the environment to the intended standard mode or platform capabilities.
