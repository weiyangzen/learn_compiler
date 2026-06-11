# Research: sources/llvm-project/clang/test/PCH/Inputs/glob-delete-with-virtual-dtor.h

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/Inputs/glob-delete-with-virtual-dtor.h`
Purpose: fixture for MS ABI deleting-destructor codegen through PCH. Important symbols are classes `H` and `S`, each with private class `operator delete`, virtual destructors, and `in_pch_tests()` performing `::delete h`. Dependencies/integration: virtual deleting destructor emission, global-vs-class delete selection, and PCH codegen. Risk/study note: ABI-sensitive; global delete syntax must bypass class delete even with virtual dtors.
