# Research: sources/gcc/libstdc++-v3/testsuite/25_algorithms/make_heap/movable.cc

## Purpose
Move-semantics coverage for make_heap, sort_heap, using move-only or rvalref-aware test helpers to ensure the algorithm does not require unintended copying.

## Important APIs/Data Structures
Algorithms under test: `make_heap`, `sort_heap`. Key local test functions: `test01()`.

## Control Flow
`main()` runs the local test helpers in file order. The helpers build move-aware sequences, invoke the algorithm, and inspect ordering or moved state to catch hidden copy requirements.

## Dependencies
Standard headers: `<functional>`, `<algorithm>`, `<iterator>`. DejaGnu directives constrain execution via `dg-do run { target c++11 }`, `dg-require-effective-target hosted`.

## Integration Points
Integrated into the libstdc++ runtime testsuite as a `dg-do run` case, so behavior is validated through exit status and `VERIFY` failures.

## Risks
These tests are only as strong as the helper move-aware types; a permissive helper can hide accidental copies.

## Test/Build Signals
Primary pass signal is successful execution with no `VERIFY` failures.
