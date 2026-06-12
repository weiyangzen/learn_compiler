# Research: sources/gcc/libstdc++-v3/testsuite/experimental/memory/shared_ptr/cons/alloc_ctor.cc

## Purpose
- This file validates the experimental `shared_ptr` specialization contract for the `alloc_ctor.cc` area, with `alloc_ctor` narrowing the check to one constructor, observer, modifier, or negative-compile regression.

## Important APIs/Data Structures
- Primary library surface: `experimental::shared_ptr`, `__gnu_test::tracker_allocator_counter`, `__gnu_test::tracker_allocator`, `D::delete_count`, `tracker_allocator_counter::reset`, `size_t`, `tracker_allocator_counter::get_allocation_count`, `tracker_allocator_counter::get_deallocation_count` ....
- Local test entrypoints are `test01, main`; they partition the scenario into small independent assertions.
- Local support types or aliases include `A, D`, which model custom comparators, allocators, deleters, or data carriers when the API needs them.
- Runtime checks are expressed with the testsuite `VERIFY` macro, so failures map directly to the specific semantic property being asserted.

## Control Flow
- The runtime flow is concentrated in `test01`, with `main` acting only as a thin harness entrypoint.

## Dependencies
- Direct header dependencies are `<experimental/memory>`, `<testsuite_hooks.h>`, `<testsuite_allocator.h>`.
- The file depends on the libstdc++ testsuite harness via `testsuite_hooks.h`, mainly for `VERIFY` and consistent failure reporting.
- It also pulls in testsuite helper data such as custom allocators or canned filesystem path samples to avoid duplicating support logic in each test.

## Integration Points
- The file integrates allocator, deleter, or pointer-category helpers with the experimental smart-pointer implementation to verify the same overload sets that user code instantiates.
- Run-mode placement means the file participates in the executable testsuite pipeline and therefore also checks basic linkability and target runtime behavior.

## Risks
- The shared-pointer tests are vulnerable to subtle ownership, array specialization, and SFINAE regressions because many files exist specifically to lock down one overload edge.
- Run tests have narrow input sets, so they are effective regression tripwires but not exhaustive behavioral proofs for the component.

## Test/Build Signals
- DejaGnu directives: `// { dg-do run { target c++14 } }`.
- The file contains 10 `VERIFY` assertion(s), indicating explicit runtime oracle checks rather than passive smoke coverage.
- A `main` function is present, so the harness builds and executes the file as a normal testsuite binary when target gates allow it.
