# Research: sources/llvm-project/clang/test/Sema/reserved-identifier.c

Source group: `group-006056-8e97418c9a1a`
Grouped report: `Docs/researches/groups/group-006056-8e97418c9a1a_research.md`

## `sources/llvm-project/clang/test/Sema/reserved-identifier.c`
Large `-Wreserved-identifier` coverage suite. It differentiates system-header/macros from user code, warns on global `_foo`, `__foo`, labels/enums/structs/typedefs with reserved spellings, suppresses some locals, and avoids double-warning on redeclarations. Integration role is lexical naming diagnostics with declaration-context sensitivity.
