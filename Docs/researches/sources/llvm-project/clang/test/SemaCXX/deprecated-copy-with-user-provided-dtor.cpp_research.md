# Research: sources/llvm-project/clang/test/SemaCXX/deprecated-copy-with-user-provided-dtor.cpp

Source group: `group-006071-97f307cbe60b`
Grouped report: `Docs/researches/groups/group-006071-97f307cbe60b_research.md`

## `sources/llvm-project/clang/test/SemaCXX/deprecated-copy-with-user-provided-dtor.cpp`
Purpose: same pattern as above, but with a user-provided destructor as the trigger. Symbols are `A::~A()` and `test()`. Integration role: diagnostic consistency for deprecated implicit copy generation.
