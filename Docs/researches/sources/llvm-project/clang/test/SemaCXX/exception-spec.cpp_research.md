# Research: sources/llvm-project/clang/test/SemaCXX/exception-spec.cpp

Source group: `group-006072-c8e5acb67a61`
Grouped report: `Docs/researches/groups/group-006072-c8e5acb67a61_research.md`

## `sources/llvm-project/clang/test/SemaCXX/exception-spec.cpp`
- Purpose: targeted C++11 exception-specification tests, especially `noexcept` matching on redeclarations, friends, special members, overrides, and dependent `noexcept(noexcept(...))`.
- Important configuration: `-fcxx-exceptions -std=c++11 -verify`.
- Important symbols: `MissingOnTemplate::foo`, `UseBeforeComplete1`..`4`, `ThrowingDtor`, `AssignmentOp::{B,D1,D2}`, `OverloadedFunctions::f`.
- Dependencies/integration: covers redeclaration merging, implicit destructor exception specs before class completion, override covariance plus exception strictness, and dependent `noexcept` computation in templates.
- Risks: matching implicit vs explicit exception specs is subtle and completion-order dependent; these are easy semantic regressions when special-member logic changes.
- Study notes: `UseBeforeComplete*` is the most instructive cluster for understanding how Clang handles friend declarations of special members before the enclosing type is complete.
