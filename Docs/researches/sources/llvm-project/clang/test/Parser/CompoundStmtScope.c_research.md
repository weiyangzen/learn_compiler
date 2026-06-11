# Research: sources/llvm-project/clang/test/Parser/CompoundStmtScope.c

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/Parser/CompoundStmtScope.c`
Purpose: parser/sema regression for block scope of typedefs. `typedef float X;` lives inside an inner compound statement, and `X Y;` afterward must error as undeclared. Integration role is correct teardown of declaration scopes.
