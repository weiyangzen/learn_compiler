# Research: sources/gcc/libstdc++-v3/testsuite/23_containers/vector/modifiers/emplace/self_emplace.cc

## Purpose
Exercises `std::vector` modifier behavior such as insert, erase, emplace, push_back, resize, or swap. The test uses `main` or helper functions plus `VERIFY` checks to validate observable behavior at run time.

## Important APIs/Data Structures
Key surfaced names include `std::vector`, `push_back`, `emplace`, `resize`, `back()`, `VERIFY`, `size()`, `begin()`. These are the types, helper wrappers, or operations that the assertions or instantiations are built around.

## Control Flow
`main` calls `test01`, `test02`, `test03`, `test04` before returning. `VERIFY` records semantic postconditions.

## Dependencies
Headers: `<vector>`, `testsuite_hooks.h`. Language mode constraints: `c++11`.

## Integration Points
The source plugs directly into the libstdc++ testsuite harness and validates one narrow surface area without extra project-local integration code.

## Risks
Because each file targets a very narrow scenario, unrelated regressions in other overloads, allocators, or iterator categories can remain undetected.

## Test/Build Signals
DejaGnu directives: `{ dg-do run { target c++11 }`. `VERIFY` count: 20. `static_assert` count: 0. Named test routines: `test01`, `test02`, `test03`, `test04`, `test05`, `main`. Primary headers: `<vector>`, `testsuite_hooks.h`.
