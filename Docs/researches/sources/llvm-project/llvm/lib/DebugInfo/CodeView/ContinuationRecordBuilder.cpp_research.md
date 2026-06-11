# Research: sources/llvm-project/llvm/lib/DebugInfo/CodeView/ContinuationRecordBuilder.cpp

Source group: `group-006320-f05a437e33eb`
Grouped report: `Docs/researches/groups/group-006320-f05a437e33eb_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/CodeView/ContinuationRecordBuilder.cpp`
Builds segmented continuation chains for oversized CodeView field/method list records. Important symbols are `ContinuationRecordBuilder::begin`, templated `writeMemberType`, `insertSegmentEnd`, `createSegmentRecord`, and `end`; it injects `LF_INDEX` continuation records and returns the final segments in reverse order so type-index backreferences point backward as required by the format. Dependencies are `BinaryStreamWriter`, `CodeViewRecordIO`-backed mapping, `RecordPrefix`, `TypeLeafKind`, and padding helpers. Integration role: enforces CodeView record size limits while preserving logical multi-record lists; risks are layout sensitivity, injected-record bookkeeping, and heavy reliance on assertions for invariants. Study notes: the long comment in `end` is the clearest explanation of the reversal/backreference strategy.
