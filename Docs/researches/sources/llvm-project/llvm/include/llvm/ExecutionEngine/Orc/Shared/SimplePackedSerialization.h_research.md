# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/Shared/SimplePackedSerialization.h

Source group: `group-006193-18a95d7e13c3`
Grouped report: `Docs/researches/groups/group-006193-18a95d7e13c3_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/Shared/SimplePackedSerialization.h`
Purpose: implements the SPS wire format used by ORC wrapper functions and remote EPC calls. Important symbols/config: `SPSOutputBuffer`, `SPSInputBuffer`, `SPSSerializationTraits`, `SPSArgList`, tuple/optional/sequence/string/map support, and serializable adapters for `Error`/`Expected`. Dependencies/integration: this is a foundational ABI layer shared with compiler-rt, and many later headers depend on its trait contracts. Risks/study notes: the header itself warns it must stay synchronized with compiler-rt; there is also a visible likely bug in `SPSSerializationTraits<SPSExpected<SPSTagT>, T>::serialize`, which calls `SPSArgList<SPSTagT>::serialize(Value)` without passing `OB`.
