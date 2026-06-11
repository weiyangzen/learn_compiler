# Research: sources/llvm-project/clang/test/SemaTemplate/typo-template-name.cpp

Source group: `group-006096-c10e9f7e65af`
Grouped report: `Docs/researches/groups/group-006096-c10e9f7e65af_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/typo-template-name.cpp`
Purpose: typo-correction tests when a non-template is followed by template arguments. It covers namespace lookup, member lookup, local variables shadowing templates, and contexts where no correction should be suggested. Integration role is user-facing diagnostic quality for template-name mistakes; risks are false-positive corrections, especially on member expressions.
