# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/CodeView/TypeHashing.h

Source group: `group-006184-4a90721d1215`
Grouped report: `Docs/researches/groups/group-006184-4a90721d1215_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/CodeView/TypeHashing.h`
Purpose: defines local and global hashing schemes for CodeView type deduplication and merge identity. Important symbols are `LocallyHashedType`, `GloballyHashedType`, `GlobalTypeHashAlg`, their `hashType/hashTypes/hashIds/hashTypeCollection` helpers, plus `DenseMapInfo` and formatter specializations; dependencies are `Hashing.h`, `CVRecord.h`, `TypeCollection.h`, and `TypeIndex.h`. Integration role is central to local/global type-table builders and type-stream mergers; risks are recursive/global hash computation for forward references, multi-pass resolution on unresolved records, and DenseMap hash quality depending on only part of the stored 8-byte global hash.
