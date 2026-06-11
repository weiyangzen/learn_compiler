# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/CodeView/TypeRecordHelpers.h

Source group: `group-006184-4a90721d1215`
Grouped report: `Docs/researches/groups/group-006184-4a90721d1215_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/CodeView/TypeRecordHelpers.h`
Purpose: declares small semantic helpers for common type-record questions. Important symbols are `isUdtForwardRef`, `getModifiedType`, `isIdRecord`, `isAggregate`, `getSizeInBytesForTypeIndex`, and `getSizeInBytesForTypeRecord`; dependencies are `CVRecord.h` and `TypeIndex.h`. Integration role is convenience logic used by stream splitters, analyzers, and printers; risk is mostly maintenance, since switch-based record classification must stay synchronized with the actual leaf-kind set.
