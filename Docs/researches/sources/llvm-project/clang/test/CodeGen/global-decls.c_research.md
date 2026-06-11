# Research: sources/llvm-project/clang/test/CodeGen/global-decls.c

Source group: `group-005767-51fcee18b3f6`
Grouped report: `Docs/researches/groups/group-005767-51fcee18b3f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/global-decls.c`
Purpose: validates LLVM linkage for weak extern declarations, weak tentative globals, weak initialized globals, and weak functions. Symbols are `g0_ext`, `g1_ext`, `g0_common`, `g0_def`, `g1_def`, and `f0` forcing references. Dependencies are ELF linkage mapping and weak attribute semantics. Integration role is object/linker contract coverage; risk is mixing up `extern_weak`, `weak`, or common/tentative treatment.
