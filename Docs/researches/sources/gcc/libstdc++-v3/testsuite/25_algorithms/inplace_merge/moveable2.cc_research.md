# Research: sources/gcc/libstdc++-v3/testsuite/25_algorithms/inplace_merge/moveable2.cc

## Purpose
Move-semantics coverage for inplace_merge, merge, using move-only or rvalref-aware test helpers to ensure the algorithm does not require unintended copying.

## Important APIs/Data Structures
Algorithms under test: `inplace_merge`, `merge`. Local helper types: `container`. Key local test functions: `are_ordered()`, `test01()`. Harness helpers come from `<testsuite_hooks.h>`, `<testsuite_iterators.h>`, `<testsuite_rvalref.h>`.

## Control Flow
`main()` runs the local test helpers in file order. Helpers use `VERIFY(...)` to assert return values, output ordering, iterator positions, or preserved stability. The helpers build move-aware sequences, invoke the algorithm, and inspect ordering or moved state to catch hidden copy requirements.

## Dependencies
Standard headers: `<algorithm>`. libstdc++ testsuite headers: `<testsuite_hooks.h>`, `<testsuite_iterators.h>`, `<testsuite_rvalref.h>`. DejaGnu directives constrain execution via `dg-do run { target c++11 }`.

## Integration Points
Integrated into the libstdc++ runtime testsuite as a `dg-do run` case, so behavior is validated through exit status and `VERIFY` failures. Move-only helper types from the testsuite bind the algorithm behavior to libstdc++ move-support guarantees.

## Risks
These tests are only as strong as the helper move-aware types; a permissive helper can hide accidental copies.

## Test/Build Signals
Primary pass signal is successful execution with no `VERIFY` failures.
