# Research: sources/gcc/libstdc++-v3/testsuite/25_algorithms/sort_heap/check_compare_by_value.cc

## Purpose
Confirms the compile-time signature expectations for `make_heap`, especially return types and admissible iterator/comparator forms, without relying on runtime data.

## Important APIs/Data Structures
- Algorithm and concept surface: `make_heap`, `sort_heap`.
- Testsuite helpers: `test_container`, `random_access_iterator_wrapper`.
- Headers in play: `<algorithm>`, `<testsuite_hooks.h>`, `<testsuite_iterators.h>`, `<testsuite_rvalref.h>`.
- Runtime assertions use `VERIFY` from the libstdc++ testsuite harness.

## Control Flow
- Defined routines: `test01`, `test02`, `test03`, `main`.
- A `main` entry point executes the helper routines and relies on `VERIFY` failures or abnormal termination to signal a regression.

## Dependencies
- DejaGnu directives: `{ dg-do run { target c++11 }`.
- Direct includes: `<algorithm>`, `<testsuite_hooks.h>`, `<testsuite_iterators.h>`, `<testsuite_rvalref.h>`.
- The file depends on libstdc++ testsuite support headers for iterator wrappers, assertion macros, generated containers, or instrumented helper types.

## Integration Points
- The testcase integrates with the public libstdc++ `<algorithm>` surface through `sort_heap` and related overloads, not private implementation details.

## Risks
- The file is narrowly targeted, so it complements broader algorithm coverage instead of replacing it.

## Test/Build Signals
- Build/run mode is specified by: `{ dg-do run { target c++11 }`.
- Success at runtime is expressed through `VERIFY` assertions.
