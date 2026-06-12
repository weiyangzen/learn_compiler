# Research: sources/gcc/libstdc++-v3/testsuite/23_containers/vector/debug/insert6_neg.cc

## Purpose
Exercises libstdc++ debug-mode `vector` checks, iterator safety, or invalidation tracking. The file is intentionally ill-formed and relies on expected diagnostics to prove the constraint or overload selection being tested.

## Important APIs/Data Structures
Key surfaced names include `std::vector`, `insert(`, `push_back`, `VERIFY`, `size()`, `begin()`, `__gnu_test::check_insert4<__gnu_debug::vector<bool>`, `__gnu_debug::vector<bool>`. These are the types, helper wrappers, or operations that the assertions or instantiations are built around.

## Control Flow
`main` calls `test01`, `test02` before returning. `VERIFY` records semantic postconditions; `dg-error` annotations mark the exact expression that must be rejected.

## Dependencies
Headers: `<vector>`, `debug/vector`, `debug/checks.h`. Test support types or helpers: `__gnu_test::check_insert4<__gnu_debug::vector<bool>`, `__gnu_debug::vector<bool>`.

## Integration Points
Integrates with libstdc++ debug mode, so behavior depends on checked iterators and container-iterator association machinery. Reuses testsuite helper allocators, iterators, ranges, or check helpers instead of open-coding all scaffolding.

## Risks
Diagnostic matching can become brittle if libstdc++ or the compiler changes wording, line attribution, or the exact instantiation backtrace. Debug-mode tests can pass while normal-mode behavior regresses, because the checked-container wrappers exercise a different code path.

## Test/Build Signals
DejaGnu directives: `{ dg-do run { xfail *-*-* }`. `VERIFY` count: 1. `static_assert` count: 0. Named test routines: `test01`, `test02`, `main`. Primary headers: `<vector>`, `debug/vector`, `debug/checks.h`.
