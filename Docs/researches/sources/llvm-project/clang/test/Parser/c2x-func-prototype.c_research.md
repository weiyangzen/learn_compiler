# Research: sources/llvm-project/clang/test/Parser/c2x-func-prototype.c

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/Parser/c2x-func-prototype.c`
Purpose: checks that identifier-list (K&R-style) function definitions are rejected in C23 but old empty-parameter-list declarations still parse appropriately. The file contrasts `ident_list(a)` with `void no_param_decl();` and `typedef void fn();`. Integration role is standard-evolution behavior for function declarators.
