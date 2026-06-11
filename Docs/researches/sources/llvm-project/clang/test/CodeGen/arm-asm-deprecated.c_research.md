# Research: sources/llvm-project/clang/test/CodeGen/arm-asm-deprecated.c

Source group: `group-005738-50db1d154e67`
Grouped report: `Docs/researches/groups/group-005738-50db1d154e67_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-asm-deprecated.c`
Purpose: diagnostics test that deprecated ARM asm instruction `setend` warns or errors depending on `-Werror`. Important symbols/config: function `set_endian`, inline asm `"setend be"`, `WARN` macro, and expected note pointing into instantiated assembly; integration is assembler diagnostic surfacing through Clang. Risks/study notes: useful for ensuring deprecation diagnostics still report source and instantiated-asm context correctly.
