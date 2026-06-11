# Research: sources/llvm-project/clang/test/DebugInfo/Generic/version-coff.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/version-coff.c`
Purpose: checks the LLVM IR module flag `Debug Info Version = 3` is present for Windows COFF builds. Key symbol is trivial `main`. Integration is module-flag emission even with/without `-g`; risk is low.
