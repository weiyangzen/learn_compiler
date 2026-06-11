# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/CodeView/SymbolDumpDelegate.h

Source group: `group-006184-4a90721d1215`
Grouped report: `Docs/researches/groups/group-006184-4a90721d1215_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/CodeView/SymbolDumpDelegate.h`
Purpose: defines an output-side extension point for relocation-aware symbol dumping. Key symbols are pure virtual `printRelocatedField` and `printBinaryBlockWithRelocs`, inheriting from `SymbolVisitorDelegate`; dependencies are `ArrayRef`, `StringRef`, and integer types. Integration role is separating generic symbol dumping from container-specific relocation rendering; risk is that clients must provide a full delegate implementation for meaningful object-file dumps.
