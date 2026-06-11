# Research: sources/llvm-project/clang/test/CodeGen/unaligned-decl.c

Source group: `group-005776-1bf0a72588ea`
Grouped report: `Docs/researches/groups/group-005776-1bf0a72588ea_research.md`

## `sources/llvm-project/clang/test/CodeGen/unaligned-decl.c`
Purpose: checks declaration-side semantics of MS `__unaligned`. Globals `a1`-`a4` and pointers `p1`-`p3` distinguish unaligned object storage from unaligned pointee type; risk is parser binding the qualifier to the wrong declarator component.
