# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/CodeView/SymbolVisitorDelegate.h

Source group: `group-006184-4a90721d1215`
Grouped report: `Docs/researches/groups/group-006184-4a90721d1215_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/CodeView/SymbolVisitorDelegate.h`
Purpose: supplies auxiliary context to symbol visitors that raw record parsing alone cannot provide. Important symbols are pure virtual `getRecordOffset`, `getFileNameForFileOffset`, and `getStringTable`; dependencies are `BinaryStreamReader` and `DebugStringTableSubsectionRef`. Integration role is bridging symbol parsing to filename/string-table resolution and absolute stream offsets; study note is that the returned string-table ref is value-semantics friendly, suggesting it is lightweight and non-owning.
