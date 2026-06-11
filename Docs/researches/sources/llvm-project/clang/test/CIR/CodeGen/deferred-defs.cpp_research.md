# Research: sources/llvm-project/clang/test/CIR/CodeGen/deferred-defs.cpp

Source group: `group-005057-d156c4a26775`
Grouped report: `Docs/researches/groups/group-005057-d156c4a26775_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/deferred-defs.cpp`
Validates deferred global emission: only referenced extern/internal globals or actual definitions should appear in CIR. `usedExternal`, `usedInternal`, and `locallyDefined` are the kept symbols; the main risk is emitting unused declarations like `unusedExternal` or the typo’d unnamed-namespace `unsedInternal`.
