# Research: sources/llvm-project/llvm/lib/DebugInfo/CodeView/SymbolRecordHelpers.cpp

Source group: `group-006321-3ba6f559a7ab`
Grouped report: `Docs/researches/groups/group-006321-3ba6f559a7ab_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/CodeView/SymbolRecordHelpers.cpp`
- Purpose: convenience helpers for scoped symbol records: deserialize specific opener kinds, read parent/end offsets, and slice symbol arrays to a scope.
- Important symbols: `createRecord<RecordT>` deserializes a `CVSymbol` into a concrete record with `cantFail`; `getScopeEndOffset`/`getScopeParentOffset` switch over scope-opening kinds (`PROC`, `BLOCK32`, `THUNK32`, `INLINESITE`); `limitSymbolArrayToScope` finds opener and closer offsets and returns `Symbols.substream(...)`.
- Dependencies / integration / risks: assumes `symbolOpensScope` and the serialized records are valid. Because deserialization uses `cantFail`, corrupt symbols become fatal rather than recoverable.
