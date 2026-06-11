# Research: sources/llvm-project/clang/test/Headers/crash-instantiated-in-scope-cxx-modules6.cpp

Source group: `group-005825-171d2fe05841`
Grouped report: `Docs/researches/groups/group-005825-171d2fe05841_research.md`

## `sources/llvm-project/clang/test/Headers/crash-instantiated-in-scope-cxx-modules6.cpp`
- Purpose: Regression for duplicated module use plus coroutine/lambda deserialization (`foo`, `bar`, `experiment_context`).
- Notes: `CoroutinePromise` deliberately captures `dummy_color` in a lambda inside a templated coroutine promise constructor, forcing declaration identity checks across module-loaded entities; this is a nuanced Sema/modules/coroutines interaction test.
