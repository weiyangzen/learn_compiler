# Research: sources/gcc/libstdc++-v3/testsuite/25_algorithms/stable_partition/moveable.cc

## Purpose
Verifies `stable_partition` works with move-only, non-copyable, or proxy-like element types so the implementation must use the intended move/swap path.

## Important APIs/Data Structures
- Algorithm and concept surface: `stable_partition`, `copy`, `equal`.
- Key local types: `Pred`.
- Testsuite helpers: `test_container`, `random_access_iterator_wrapper`.
- Headers in play: `<algorithm>`, `<functional>`, `<testsuite_hooks.h>`, `<testsuite_iterators.h>`, `<testsuite_rvalref.h>`.
- Runtime assertions use `VERIFY` from the libstdc++ testsuite harness.

## Control Flow
- Defined routines: `test01`, `test02`, `main`.
- A `main` entry point executes the helper routines and relies on `VERIFY` failures or abnormal termination to signal a regression.

## Dependencies
- DejaGnu directives: `{ dg-do run { target c++11 }`; `{ dg-require-effective-target hosted`.
- Direct includes: `<algorithm>`, `<functional>`, `<testsuite_hooks.h>`, `<testsuite_iterators.h>`, `<testsuite_rvalref.h>`.
- The file depends on libstdc++ testsuite support headers for iterator wrappers, assertion macros, generated containers, or instrumented helper types.

## Integration Points
- The testcase integrates with the public libstdc++ `<algorithm>` surface through `stable_partition` and related overloads, not private implementation details.

## Risks
- A fallback to copy-based implementation strategy would regress this case while leaving copyable test data unaffected.

## Test/Build Signals
- Build/run mode is specified by: `{ dg-do run { target c++11 }`; `{ dg-require-effective-target hosted`.
- Success at runtime is expressed through `VERIFY` assertions.
- Additional DejaGnu options/requirements constrain the environment to the intended standard mode or platform capabilities.
