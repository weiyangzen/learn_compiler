# Research: sources/llvm-project/clang/test/DebugInfo/Generic/mips-debug-info-bitfield.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/mips-debug-info-bitfield.c`
Purpose: validates MIPS bitfield member offsets, especially omission of offset for the first field. Key symbols are `struct fields`, members `a/b`, and `DIFlagBitField`. Integration is target-specific bitfield layout into debug metadata; risk is ABI/layout rule changes.
