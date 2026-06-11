# Research: sources/llvm-project/clang/test/SemaTemplate/template-decl-fail.cpp

Source group: `group-006096-c10e9f7e65af`
Grouped report: `Docs/researches/groups/group-006096-c10e9f7e65af_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/template-decl-fail.cpp`
Purpose: negative parsing/Sema tests for illegal template declarations on `typedef`, `enum`, and malformed function syntax. Important points are the forbidden `template<typename T> typedef`, templated enum attempt, and odd `enum e0 f0(...)` declaration. Integration role is parser+Sema error coverage; risks are mainly diagnostic quality.
