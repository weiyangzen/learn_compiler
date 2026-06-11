# Research: sources/llvm-project/clang/test/SemaTemplate/lambda-capture-pack.cpp

Source group: `group-006095-e9ada5562426`
Grouped report: `Docs/researches/groups/group-006095-e9ada5562426_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/lambda-capture-pack.cpp`
Tests pack expansion behavior in lambda captures and a warning path through a generic lambda in constexpr context. `check_sizes<T...>([=]{...}...)` contrasts per-element capture with `[=]{((void)&v,...);}` capturing all pack elements; `PR41576` checks instantiation notes and comma warnings. Integration role is template/lambda pack semantics in C++20; risk is capture-layout assumptions and warning wording.
