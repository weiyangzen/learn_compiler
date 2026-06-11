# Research: sources/llvm-project/clang/test/CodeGen/thinlto-inline-asm2.c

Source group: `group-005776-1bf0a72588ea`
Grouped report: `Docs/researches/groups/group-005776-1bf0a72588ea_research.md`

## `sources/llvm-project/clang/test/CodeGen/thinlto-inline-asm2.c`
Purpose: tests ThinLTO internalization when a definition is only referenced from inline asm. `ref` references `ff_h264_cabac_tables` invisibly to the IR symtab, while `__attribute__((used))` on the definition forces retention; the risk is internalizing or dropping symbols that only asm can see.
