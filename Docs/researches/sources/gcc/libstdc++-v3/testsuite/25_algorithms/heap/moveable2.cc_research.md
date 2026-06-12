# Research: sources/gcc/libstdc++-v3/testsuite/25_algorithms/heap/moveable2.cc

## Purpose
Move-semantics coverage for make_heap, pop_heap, push_heap, sort_heap, using move-only or rvalref-aware test helpers to ensure the algorithm does not require unintended copying.

## Important APIs/Data Structures
Algorithms under test: `make_heap`, `pop_heap`, `push_heap`, `sort_heap`. Local helper types: `container`, `container_ref`. Key local test functions: `are_ordered()`, `are_ordered_int()`, `check_make()`, `check_pop()`, `check_sort()`, `check_push()`, `test01()`. Harness helpers come from `<testsuite_hooks.h>`, `<testsuite_iterators.h>`, `<testsuite_rvalref.h>`.

## Control Flow
`main()` runs the local test helpers in file order. Helpers use `VERIFY(...)` to assert return values, output ordering, iterator positions, or preserved stability. The helpers build move-aware sequences, invoke the algorithm, and inspect ordering or moved state to catch hidden copy requirements.

## Dependencies
Standard headers: `<algorithm>`. libstdc++ testsuite headers: `<testsuite_hooks.h>`, `<testsuite_iterators.h>`, `<testsuite_rvalref.h>`. DejaGnu directives constrain execution via `dg-options "-DITERATIONS=5" { target simulator }`, `dg-do run { target c++11 }`.

## Integration Points
Integrated into the libstdc++ runtime testsuite as a `dg-do run` case, so behavior is validated through exit status and `VERIFY` failures. Move-only helper types from the testsuite bind the algorithm behavior to libstdc++ move-support guarantees.

## Risks
These tests are only as strong as the helper move-aware types; a permissive helper can hide accidental copies.

## Test/Build Signals
Primary pass signal is successful execution with no `VERIFY` failures.
