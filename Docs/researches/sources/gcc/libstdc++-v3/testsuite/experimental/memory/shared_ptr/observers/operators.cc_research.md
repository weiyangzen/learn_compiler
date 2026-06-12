# Research: sources/gcc/libstdc++-v3/testsuite/experimental/memory/shared_ptr/observers/operators.cc

## Purpose
- This file validates the experimental `shared_ptr` specialization contract for the `operators.cc` area, with `operators` narrowing the check to one constructor, observer, modifier, or negative-compile regression.

## Important APIs/Data Structures
- Primary library surface: `experimental::shared_ptr`, `shared_ptr`, `VERIFY`.
- Local test entrypoints are `test01, test02, test03, test04, main`; they partition the scenario into small independent assertions.
- Local support types or aliases include `A`, which model custom comparators, allocators, deleters, or data carriers when the API needs them.
- Runtime checks are expressed with the testsuite `VERIFY` macro, so failures map directly to the specific semantic property being asserted.

## Control Flow
- Control starts in `test01` and proceeds through `test02, test03, test04` before `main` dispatches them in source order.
- The core checks iterate over small tables of inputs, which lets one function cover several path spellings, addresses, allocators, or buffer shapes without extra harness machinery.

## Dependencies
- Direct header dependencies are `<experimental/memory>`, `<testsuite_hooks.h>`.
- The file depends on the libstdc++ testsuite harness via `testsuite_hooks.h`, mainly for `VERIFY` and consistent failure reporting.

## Integration Points
- The file integrates allocator, deleter, or pointer-category helpers with the experimental smart-pointer implementation to verify the same overload sets that user code instantiates.
- Run-mode placement means the file participates in the executable testsuite pipeline and therefore also checks basic linkability and target runtime behavior.

## Risks
- The shared-pointer tests are vulnerable to subtle ownership, array specialization, and SFINAE regressions because many files exist specifically to lock down one overload edge.
- Run tests have narrow input sets, so they are effective regression tripwires but not exhaustive behavioral proofs for the component.

## Test/Build Signals
- DejaGnu directives: `// { dg-do run { target c++14 } }`.
- The file contains 6 `VERIFY` assertion(s), indicating explicit runtime oracle checks rather than passive smoke coverage.
- A `main` function is present, so the harness builds and executes the file as a normal testsuite binary when target gates allow it.
