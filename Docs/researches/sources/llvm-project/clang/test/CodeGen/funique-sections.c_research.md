# Research: sources/llvm-project/clang/test/CodeGen/funique-sections.c

Source group: `group-005767-51fcee18b3f6`
Grouped report: `Docs/researches/groups/group-005767-51fcee18b3f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/funique-sections.c`
Purpose: tests `-fno-unique-section-names` with function/data sections on ELF. Symbols are `hello` and `world`; plain checks expect repeated generic `.text` / `.rodata` sections marked `unique`, while the default unique-name mode emits `.text.world` and `.rodata.hello`. Dependencies are x86 section emission and naming policy. Study note: this distinguishes uniqueness of section identity from uniqueness of section names.
