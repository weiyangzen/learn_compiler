# Research: sources/gcc/libstdc++-v3/testsuite/25_algorithms/sort_heap/complexity.cc

## Purpose
Checks that `size_t` stays within its intended operation-count bound using an instrumented comparison counter.

## Important APIs/Data Structures
- Algorithm and concept surface: `size_t`, `random_device`, `uniform_int_distribution`, `vector`, `make_heap`, `sort_heap`, `log2`.
- Testsuite helpers: `counter_type`.
- Headers in play: `<random>`, `<vector>`, `<algorithm>`, `<testsuite_counter_type.h>`, `<testsuite_hooks.h>`.
- Runtime assertions use `VERIFY` from the libstdc++ testsuite harness.

## Control Flow
- Defined routines: `test01`, `main`.
- A `main` entry point executes the helper routines and relies on `VERIFY` failures or abnormal termination to signal a regression.

## Dependencies
- DejaGnu directives: `{ dg-do run { target c++11 }`; `{ dg-require-cmath ""`; `{ dg-require-cstdint ""`; `{ dg-require-effective-target random_device`.
- Direct includes: `<cmath>`, `<random>`, `<vector>`, `<algorithm>`, `<testsuite_counter_type.h>`, `<testsuite_hooks.h>`.
- The file depends on libstdc++ testsuite support headers for iterator wrappers, assertion macros, generated containers, or instrumented helper types.

## Integration Points
- The testcase integrates with the public libstdc++ `<algorithm>` surface through `sort_heap` and related overloads, not private implementation details.

## Risks
- Operation-count tests are sensitive to algorithmic regressions and, occasionally, to changes in how counted helper types model comparisons.

## Test/Build Signals
- Build/run mode is specified by: `{ dg-do run { target c++11 }`; `{ dg-require-cmath ""`; `{ dg-require-cstdint ""`; `{ dg-require-effective-target random_device`.
- Success at runtime is expressed through `VERIFY` assertions.
- Additional DejaGnu options/requirements constrain the environment to the intended standard mode or platform capabilities.
