# Research: sources/gcc/libstdc++-v3/testsuite/23_containers/vector/debug/move_assign_neg.cc

## Purpose
Exercises libstdc++ debug-mode `vector` checks, iterator safety, or invalidation tracking. The file is intentionally ill-formed and relies on expected diagnostics to prove the constraint or overload selection being tested.

## Important APIs/Data Structures
Key surfaced names include `VERIFY`, `begin()`, `__gnu_test::propagating_allocator<int`, `__gnu_debug::vector<int`. These are the types, helper wrappers, or operations that the assertions or instantiations are built around.

## Control Flow
`main` calls `test01` before returning. `VERIFY` records semantic postconditions; `dg-error` annotations mark the exact expression that must be rejected.

## Dependencies
Headers: `debug/vector`, `testsuite_allocator.h`, `testsuite_hooks.h`. Language mode constraints: `c++11`. Test support types or helpers: `__gnu_test::propagating_allocator<int`, `__gnu_debug::vector<int`.

## Integration Points
Integrates with libstdc++ debug mode, so behavior depends on checked iterators and container-iterator association machinery. Reuses testsuite helper allocators, iterators, ranges, or check helpers instead of open-coding all scaffolding.

## Risks
Diagnostic matching can become brittle if libstdc++ or the compiler changes wording, line attribution, or the exact instantiation backtrace. Debug-mode tests can pass while normal-mode behavior regresses, because the checked-container wrappers exercise a different code path.

## Test/Build Signals
DejaGnu directives: `{ dg-do run { target c++11 xfail *-*-* }`. `VERIFY` count: 1. `static_assert` count: 0. Named test routines: `test01`, `main`. Primary headers: `debug/vector`, `testsuite_allocator.h`, `testsuite_hooks.h`.
