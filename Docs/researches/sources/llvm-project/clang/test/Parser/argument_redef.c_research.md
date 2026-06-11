# Research: sources/llvm-project/clang/test/Parser/argument_redef.c

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/Parser/argument_redef.c`
Purpose: checks redeclaration diagnostics for function parameters shadowed in the same scope. `void foo(int A) { int A; }` should diagnose redefinition and note the parameter. Integration role is local-scope name collision handling.
