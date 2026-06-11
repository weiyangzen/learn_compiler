# Research: sources/llvm-project/clang/test/DebugInfo/Generic/programming-language.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/programming-language.c`
Purpose: validates compile-unit language codes for C standards under strict and non-strict DWARF. Important config is `-std=c11/c17`, `-dwarf-version=3/5`, and `-gstrict-dwarf`. Integration is mapping language standard to `DW_LANG_*`; risk is evolving consumer support policy, especially C17 intentionally still mapping to C11 here.
