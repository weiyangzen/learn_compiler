# Research: sources/llvm-project/clang/test/SemaTemplate/template-args-deduction-aggregates.cpp

Source group: `group-006096-c10e9f7e65af`
Grouped report: `Docs/researches/groups/group-006096-c10e9f7e65af_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/template-args-deduction-aggregates.cpp`
Purpose: regression for aggregate template-argument deduction in C++20 with inherited bases and packs. `B : S<Args...>, Args...` plus `B b{S<T, U>{}}` is the whole signal. Integration role is tiny but specific: ensure no-diagnostic deduction through aggregate initialization.
