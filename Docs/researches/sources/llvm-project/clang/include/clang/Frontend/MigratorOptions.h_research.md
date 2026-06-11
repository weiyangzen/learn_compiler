# Research: sources/llvm-project/clang/include/clang/Frontend/MigratorOptions.h

Source group: `group-004803-90130392681e`
Grouped report: `Docs/researches/groups/group-004803-90130392681e_research.md`

## `sources/llvm-project/clang/include/clang/Frontend/MigratorOptions.h`
- Purpose: minimal option bag for migration-related frontend behavior.
- Important symbols/configuration: only two bitflags, `NoNSAllocReallocError` and `NoFinalizeRemoval`, defaulting to false.
- Integration/risk/study notes: simple data holder, but notable because `CompilerInvocation` carries it alongside major option families. The small surface suggests narrowly scoped legacy/ObjC migration features.
