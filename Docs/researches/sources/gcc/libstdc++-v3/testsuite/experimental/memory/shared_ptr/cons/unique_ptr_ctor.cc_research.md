# Research: sources/gcc/libstdc++-v3/testsuite/experimental/memory/shared_ptr/cons/unique_ptr_ctor.cc

## Purpose
- This file validates the experimental `shared_ptr` specialization contract for the `unique_ptr_ctor.cc` area, with `unique_ptr_ctor` narrowing the check to one constructor, observer, modifier, or negative-compile regression.

## Important APIs/Data Structures
- Primary library surface: `experimental::enable_shared_from_this`, `experimental::shared_ptr`, `experimental::is_constructible_v`, `unique_ptr`, `move`, `bad_weak_ptr`, `shared_ptr`, `static_assert` ....
- Local test entrypoints are `test01, test02, main`; they partition the scenario into small independent assertions.
- Local support types or aliases include `A, B`, which model custom comparators, allocators, deleters, or data carriers when the API needs them.
- Runtime checks are expressed with the testsuite `VERIFY` macro, so failures map directly to the specific semantic property being asserted.
- Compile-time coverage relies on `static_assert`, which makes the file double as an ABI/signature regression guard for templates and constexpr APIs.

## Control Flow
- Control starts in `test01` and proceeds through `test02` before `main` dispatches them in source order.
- Error-path validation is split between explicit error-code calls and exception assertions, so the control flow checks both success and failure entrypoints.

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
- The file contains 10 `VERIFY` assertion(s), indicating explicit runtime oracle checks rather than passive smoke coverage.
- There are 12 `static_assert` check(s), so the compiler itself is part of the regression oracle.
- A `main` function is present, so the harness builds and executes the file as a normal testsuite binary when target gates allow it.
