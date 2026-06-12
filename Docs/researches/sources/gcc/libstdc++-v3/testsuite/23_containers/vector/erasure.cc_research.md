# Research: sources/gcc/libstdc++-v3/testsuite/23_containers/vector/erasure.cc

## Purpose
Exercises free-function erasure support for `std::vector`. The test uses `main` or helper functions plus `VERIFY` checks to validate observable behavior at run time.

## Important APIs/Data Structures
Key surfaced names include `std::vector`, `erase_if`, `erase(`, `VERIFY`. These are the types, helper wrappers, or operations that the assertions or instantiations are built around.

## Control Flow
`main` calls `test01`, `test02` before returning. `VERIFY` records semantic postconditions.

## Dependencies
Headers: `<vector>`, `testsuite_hooks.h`. Language mode constraints: `c++20`. Harness conditions: `add-options`.

## Integration Points
Checks a feature-test macro value, tying the source to the library versioning surface in addition to implementation behavior.

## Risks
Because each file targets a very narrow scenario, unrelated regressions in other overloads, allocators, or iterator categories can remain undetected.

## Test/Build Signals
DejaGnu directives: `{ dg-do run { target c++20 }`; `{ dg-add-options no_pch`. `VERIFY` count: 6. `static_assert` count: 0. Named test routines: `test01`, `test02`, `main`. Primary headers: `<vector>`, `testsuite_hooks.h`.
