# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/CodeView/GlobalTypeTableBuilder.h

Source group: `group-006184-4a90721d1215`
Grouped report: `Docs/researches/groups/group-006184-4a90721d1215_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/CodeView/GlobalTypeTableBuilder.h`
Purpose: implements a mutable `TypeCollection` that deduplicates records using global hashes, suitable for cross-stream/type-graph merging. Key symbols are `HashedRecords`, `SeenRecords`, `SeenHashes`, `insertRecordAs`, `insertRecordBytes`, `insertRecord`, and `writeLeafType`, backed by a caller-owned `BumpPtrAllocator` and `SimpleTypeSerializer`; dependencies include `TypeHashing.h`, `TypeCollection.h`, and `ContinuationRecordBuilder`. Integration role is building canonicalized TPI/IPI tables; major risks are the forward-reference path that temporarily maps to `SimpleTypeKind::NotTranslated`, mandatory 4-byte record alignment, and correctness depending on the global-hash algorithm and later second-pass resolution.
