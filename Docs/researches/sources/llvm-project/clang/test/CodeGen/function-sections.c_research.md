# Research: sources/llvm-project/clang/test/CodeGen/function-sections.c

Source group: `group-005767-51fcee18b3f6`
Grouped report: `Docs/researches/groups/group-005767-51fcee18b3f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/function-sections.c`
Purpose: checks `-ffunction-sections` and `-fdata-sections` assembly output both directly and through a ThinLTO backend path. Symbols are `hello` and `world`; checks compare plain placement with `.text.world` or `.rodata.hello` section naming under the relevant flags. Dependencies are x86 asm emission, section assignment, and preservation through ThinLTO IR/backend handoff. Risk is losing per-symbol sectioning during LTO re-emission.
