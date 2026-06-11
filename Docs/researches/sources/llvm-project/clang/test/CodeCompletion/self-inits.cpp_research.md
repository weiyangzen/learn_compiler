# Research: sources/llvm-project/clang/test/CodeCompletion/self-inits.cpp

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeCompletion/self-inits.cpp`
Purpose: regression for code completion inside a self-initialization context. Important detail is `foo` at global scope plus a `RUN` line that completes at column 11 and `CC1-NOT: foo`; integration is Clang cc1 + FileCheck; risk is accidental self-reference leakage in completion results.
