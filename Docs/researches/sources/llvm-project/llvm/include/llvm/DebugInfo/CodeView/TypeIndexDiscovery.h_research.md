# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/CodeView/TypeIndexDiscovery.h

Source group: `group-006184-4a90721d1215`
Grouped report: `Docs/researches/groups/group-006184-4a90721d1215_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/CodeView/TypeIndexDiscovery.h`
Purpose: declares utilities to discover embedded `TypeIndex` references inside raw type or symbol records. Important symbols are `TiRefKind`, `TiReference`, `discoverTypeIndices(...)`, and `discoverTypeIndicesInSymbol(...)`; dependencies are `CVRecord.h` and `SmallVectorImpl`. Integration role is support for remapping, hashing, and merge passes that must rewrite embedded indices; study note is that unknown symbol records report `false` instead of an `Error`, so callers must distinguish unsupported formats from empty results.
