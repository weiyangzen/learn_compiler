# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/CodeView/EnumTables.h

Source group: `group-006184-4a90721d1215`
Grouped report: `Docs/researches/groups/group-006184-4a90721d1215_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/CodeView/EnumTables.h`
Purpose: declares enum-to-string lookup tables for many CodeView enums and flags. Important symbols are the many `get*Names()` functions returning `ArrayRef<EnumEntry<...>>`, covering symbol kinds, type leaves, registers, languages, flags, section characteristics, and more; dependencies are `COFF.h`, `CodeView.h`, and `EnumEntry`. Integration role is diagnostics/dumping rather than core parsing; study note is that coverage completeness depends entirely on the `.cpp` definitions not shown here.
