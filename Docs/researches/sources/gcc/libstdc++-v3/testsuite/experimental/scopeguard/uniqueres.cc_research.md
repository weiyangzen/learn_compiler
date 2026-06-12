# Research: sources/gcc/libstdc++-v3/testsuite/experimental/scopeguard/uniqueres.cc

## Purpose
Exercises unique_resource to verify acquisition ownership, deleter invocation, and release/reset state transitions. The file is concise (311 non-comment lines) and is structured as a narrowly scoped regression/conformance probe rather than a reusable library implementation unit.

## Important APIs/Data Structures
- Primary headers: `experimental/scope`, `testsuite_hooks.h`.
- Local types: `val`, `del`, `exval`, `NothrowMove`, `ThrowOnCopy`, `CopyVal`, `Del`, `CopyDel`.
- Key routines: `test_default_cons`, `operator`, `test_cons`, `test_move_cons`, `test_assign`, `test_modifiers`, `test_observers`, `test_make_checked`.

## Control Flow
- Execution is anchored by `main`, which either runs helper test functions or consists entirely of compile-time assertions evaluated during translation.
- Supporting helpers partition the checks into focused scenarios: `test_default_cons`, `operator`, `test_cons`, `test_move_cons`, `test_assign`.
- Exception paths are exercised explicitly with `try`/`catch` blocks so the test can distinguish successful operations from strong-guarantee regressions.
- A significant part of the flow may be compile-time only: `static_assert` expressions encode the pass/fail condition without requiring runtime execution.
- Runtime validation uses `VERIFY` from the testsuite hooks, which aborts the dg run when a postcondition or invariant is violated.

## Dependencies
- Direct header dependencies are `experimental/scope`, `testsuite_hooks.h`.
- `testsuite_hooks.h` supplies the `VERIFY` macro and the conventional libstdc++ dg runtime assertion behavior.
- The file also depends on dejagnu dg directives for mode selection and target gating: `{ dg-do run { target c++20 } }`; `{ dg-add-options no_pch }`.

## Integration Points
- This file integrates into the libstdc++ testsuite by living under `testsuite/experimental/...`, so its result contributes to conformance/regression coverage for the Library Fundamentals TS implementation.
- Its primary library integration point is the experimental header interface: `experimental/scope`.

## Risks
- Runtime checks are typically narrow examples, so a passing result does not guarantee exhaustive coverage across all value categories, allocators, or target ABIs.
- Exception-safety tests depend on handcrafted throwing types; they are effective for specific transitions but may not model every allocator or user-defined type interaction.

## Test/Build Signals
- Dejagnu directives declare how the file is expected to participate: `{ dg-do run { target c++20 } }`; `{ dg-add-options no_pch }`.
- Pass/fail signals come from `VERIFY`, `static_assert`, `assert`.
