# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/CodeView/TypeStreamMerger.h

Source group: `group-006184-4a90721d1215`
Grouped report: `Docs/researches/groups/group-006184-4a90721d1215_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/CodeView/TypeStreamMerger.h`
Purpose: declares APIs for merging source type/id streams into destination builders while producing source-to-destination `TypeIndex` maps. Important symbols are `PCHMergerInfo`, `mergeTypeRecords`, `mergeIdRecords`, and `mergeTypeAndIdRecords` overloads for both `MergingTypeTableBuilder` and `GlobalTypeTableBuilder`; dependencies are `CVRecord.h`, builder classes, and `GloballyHashedType`. Integration role is the public merge/remap entry point for CodeView type pipelines and PCH-aware flows; risks are heavy dependence on correct caller-provided remap vectors/hash arrays and the sentinel-style `EndPrecompIndex = ~0U`.
