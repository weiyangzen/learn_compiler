# Research: sources/llvm-project/clang/test/PCH/cxx2a-template-lambdas.cpp

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/cxx2a-template-lambdas.cpp`
Purpose: PCH coverage for templated lambdas in C++20. Important symbols are `l1`..`l4` using type, non-type, `auto`, and template-template parameters, plus later static_asserts. Dependencies/integration: lambda closure templates and call-operator template instantiation. Risk/study note: template-template lambda parameter in `l4` is a nice corner case.
