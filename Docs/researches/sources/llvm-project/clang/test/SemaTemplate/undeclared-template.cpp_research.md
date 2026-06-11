# Research: sources/llvm-project/clang/test/SemaTemplate/undeclared-template.cpp

Source group: `group-006096-c10e9f7e65af`
Grouped report: `Docs/researches/groups/group-006096-c10e9f7e65af_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/undeclared-template.cpp`
Purpose: checks diagnostics when an undeclared template name appears in variable and function template declarations. `notdefined<T::any>` is used in contexts where Clang currently diagnoses differently, and the comments call out missing disambiguation improvements. Risks/study: current behavior is intentionally imperfect; the file documents those parser limitations.
