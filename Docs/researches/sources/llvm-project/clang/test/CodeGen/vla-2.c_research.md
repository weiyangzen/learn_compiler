# Research: sources/llvm-project/clang/test/CodeGen/vla-2.c

Source group: `group-005776-1bf0a72588ea`
Grouped report: `Docs/researches/groups/group-005776-1bf0a72588ea_research.md`

## `sources/llvm-project/clang/test/CodeGen/vla-2.c`
Purpose: verifies that an aligned VLA local produces an aligned `alloca`. `foo` with `int var[a] __attribute__((aligned(16)))` is minimal; risk is alignment attributes being ignored on VLA allocas.
