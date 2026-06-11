# Research: sources/llvm-project/clang/test/Parser/control-scope.c

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/Parser/control-scope.c`
Purpose: scope/regression test showing enum definitions inside control expressions create names only within that scope. Reusing enumerator `a` in a later `sizeof(enum {a})` inside the same `if`/return sequence should trigger redefinition in C90 verify mode. Integration role is control-expression scope management.
