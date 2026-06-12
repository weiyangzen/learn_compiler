# Research: sources/gcc/libstdc++-v3/testsuite/25_algorithms/sort/moveable.cc

## Purpose
Verifies `partial_sort` works with move-only, non-copyable, or proxy-like element types so the implementation must use the intended move/swap path.

## Important APIs/Data Structures
- Algorithm and concept surface: `partial_sort`, `copy`, `sort`.
- Testsuite helpers: `test_container`, `random_access_iterator_wrapper`.
- Headers in play: `<algorithm>`, `<testsuite_hooks.h>`, `<testsuite_iterators.h>`, `<testsuite_rvalref.h>`.
- Runtime assertions use `VERIFY` from the libstdc++ testsuite harness.

## Control Flow
- Defined routines: `test01`, `order`, `test02`, `main`.
- A `main` entry point executes the helper routines and relies on `VERIFY` failures or abnormal termination to signal a regression.

## Dependencies
- DejaGnu directives: `{ dg-do run { target c++11 }`.
- Direct includes: `<algorithm>`, `<testsuite_hooks.h>`, `<testsuite_iterators.h>`, `<testsuite_rvalref.h>`.
- The file depends on libstdc++ testsuite support headers for iterator wrappers, assertion macros, generated containers, or instrumented helper types.

## Integration Points
- The testcase integrates with the public libstdc++ `<algorithm>` surface through `sort` and related overloads, not private implementation details.

## Risks
- A fallback to copy-based implementation strategy would regress this case while leaving copyable test data unaffected.

## Test/Build Signals
- Build/run mode is specified by: `{ dg-do run { target c++11 }`.
- Success at runtime is expressed through `VERIFY` assertions.
