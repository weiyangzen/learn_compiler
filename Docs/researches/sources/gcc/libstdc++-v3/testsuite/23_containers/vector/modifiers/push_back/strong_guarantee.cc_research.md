# Research: sources/gcc/libstdc++-v3/testsuite/23_containers/vector/modifiers/push_back/strong_guarantee.cc

## Purpose
Exercises `std::vector` modifier behavior such as insert, erase, emplace, push_back, resize, or swap. The test uses `main` or helper functions plus `VERIFY` checks to validate observable behavior at run time.

## Important APIs/Data Structures
Key surfaced names include `std::vector`, `push_back`, `resize`, `VERIFY`. These are the types, helper wrappers, or operations that the assertions or instantiations are built around.

## Control Flow
`main` calls `test01` before returning. `VERIFY` records semantic postconditions.

## Dependencies
Headers: `<vector>`, `testsuite_hooks.h`. Language mode constraints: `c++11`.

## Integration Points
Exercises exception paths, making the test sensitive to allocator or value-type unwinding and clean-up guarantees.

## Risks
Exception-path tests are sensitive to configuration differences such as exceptions being disabled or alternate unwinding details.

## Test/Build Signals
DejaGnu directives: `{ dg-do run { target c++11 }`. `VERIFY` count: 2. `static_assert` count: 0. Named test routines: `check`, `test01`, `main`. Primary headers: `<vector>`, `testsuite_hooks.h`.
