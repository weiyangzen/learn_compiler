# Research: sources/gcc/libstdc++-v3/testsuite/experimental/memory_resource/new_delete_resource.cc

## Purpose
- This file checks `std::experimental::pmr` machinery around `new_delete_resource`, focusing on resource identity, allocation behavior, or adaptation rules rather than broad allocator integration.

## Important APIs/Data Structures
- Primary library surface: `experimental::pmr::memory_resource`, `experimental::pmr::new_delete_resource`, `size_t`, `bad_alloc`, `free`, `uintptr_t`, `max_align_t`, `VERIFY`.
- Local test entrypoints are `test01, test02, test03, main`; they partition the scenario into small independent assertions.
- Runtime checks are expressed with the testsuite `VERIFY` macro, so failures map directly to the specific semantic property being asserted.
- Historical regression anchors: `PR libstdc++/77691`.

## Control Flow
- Control starts in `test01` and proceeds through `test02, test03` before `main` dispatches them in source order.

## Dependencies
- Direct header dependencies are `<experimental/memory_resource>`, `<cstdlib>`, `<cstdint>`, `<testsuite_hooks.h>`.
- The file depends on the libstdc++ testsuite harness via `testsuite_hooks.h`, mainly for `VERIFY` and consistent failure reporting.

## Integration Points
- Run-mode placement means the file participates in the executable testsuite pipeline and therefore also checks basic linkability and target runtime behavior.

## Risks
- Allocator and alignment tests can fail on unusual ABIs or allocator backends even when the high-level API shape is unchanged, making them good but implementation-sensitive probes.
- Run tests have narrow input sets, so they are effective regression tripwires but not exhaustive behavioral proofs for the component.

## Test/Build Signals
- DejaGnu directives: `// { dg-do run { target c++14 } }`, `// { dg-require-cstdint "" }`.
- The file contains 33 `VERIFY` assertion(s), indicating explicit runtime oracle checks rather than passive smoke coverage.
- A `main` function is present, so the harness builds and executes the file as a normal testsuite binary when target gates allow it.
