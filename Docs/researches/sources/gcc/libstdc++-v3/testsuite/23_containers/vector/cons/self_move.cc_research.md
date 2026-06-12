# Research: sources/gcc/libstdc++-v3/testsuite/23_containers/vector/cons/self_move.cc

## Purpose
Exercises `std::vector` construction, copy/move, allocator, or deduction behavior. The test uses `main` or helper functions plus `VERIFY` checks to validate observable behavior at run time.

## Important APIs/Data Structures
Key surfaced names include `std::vector`, `VERIFY`, `begin()`, `__gnu_debug::vector<int>>`, `__gnu_debug::vector<std::vector<int>>>`. These are the types, helper wrappers, or operations that the assertions or instantiations are built around.

## Control Flow
`main` performs the checks directly in the translation unit entry point. `VERIFY` records semantic postconditions.

## Dependencies
Headers: `<vector>`, `debug/vector`, `testsuite_hooks.h`. Language mode constraints: `c++11`. Test support types or helpers: `__gnu_debug::vector<int>>`, `__gnu_debug::vector<std::vector<int>>>`.

## Integration Points
Integrates with libstdc++ debug mode, so behavior depends on checked iterators and container-iterator association machinery.

## Risks
Because each file targets a very narrow scenario, unrelated regressions in other overloads, allocators, or iterator categories can remain undetected.

## Test/Build Signals
DejaGnu directives: `{ dg-do run { target c++11 }`. `VERIFY` count: 2. `static_assert` count: 0. Named test routines: `test`, `main`. Primary headers: `<vector>`, `debug/vector`, `testsuite_hooks.h`.
