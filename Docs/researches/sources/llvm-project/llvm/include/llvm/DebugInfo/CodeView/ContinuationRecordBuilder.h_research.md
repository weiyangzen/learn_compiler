# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/CodeView/ContinuationRecordBuilder.h

Source group: `group-006183-59c462cabfdc`
Grouped report: `Docs/researches/groups/group-006183-59c462cabfdc_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/CodeView/ContinuationRecordBuilder.h`
Purpose: builder for CodeView records that must be split into continuation segments, such as field lists and method overload lists.

Key symbols/config: `ContinuationRecordKind`, tracked `SegmentOffsets`, `AppendingBinaryByteStream Buffer`, `TypeRecordMapping`, `InjectedSegmentBytes`; API is `begin`, templated `writeMemberType`, and `end(TypeIndex) -> vector<CVType>`. Dependencies/integration: works with `AppendingTypeTableBuilder` and CodeView type-record mapping. Risks/study notes: continuation generation depends on segment-size accounting and synthetic “continuation” references, so offset math is the core implementation concern.
