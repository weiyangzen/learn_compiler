# Research: sources/llvm-project/clang/test/Parser/argument_scope.c

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/Parser/argument_scope.c`
Purpose: ensures a parameter name can shadow a typedef name in function scope. `typedef struct foo foo;` is followed by `void blah(int foo)`, and assignments to `foo` should work. Integration role is C identifier namespace/scope handling.
