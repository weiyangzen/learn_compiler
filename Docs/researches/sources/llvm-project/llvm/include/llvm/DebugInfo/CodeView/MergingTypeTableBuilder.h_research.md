# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/CodeView/MergingTypeTableBuilder.h

Source group: `group-006184-4a90721d1215`
Grouped report: `Docs/researches/groups/group-006184-4a90721d1215_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/CodeView/MergingTypeTableBuilder.h`
Purpose: provides a mutable `TypeCollection` that deduplicates by local hashes/serialized bytes within a merge context. Important symbols are `HashedRecords` keyed by `LocallyHashedType`, `SeenRecords`, `insertRecordAs`, `insertRecordBytes`, `insertRecord`, and `writeLeafType`; dependencies include `TypeHashing.h`, `SimpleTypeSerializer.h`, and `BumpPtrAllocator`. Integration role is cheaper than global hashing when remapped back-references remain stream-local; risk is that local hashes are only meaningful after appropriate remapping, so misuse across unrelated streams would produce incorrect deduplication.
