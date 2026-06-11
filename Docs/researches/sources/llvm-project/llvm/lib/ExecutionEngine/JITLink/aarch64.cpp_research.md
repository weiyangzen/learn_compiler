# Research: sources/llvm-project/llvm/lib/ExecutionEngine/JITLink/aarch64.cpp

Source group: `group-006333-b422aeded87a`
Grouped report: `Docs/researches/groups/group-006333-b422aeded87a_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/JITLink/aarch64.cpp`
Defines generic aarch64 edge-kind names, constant block templates, GOT/PLT registration helpers, and the executor-side pointer-auth lowering flow. Important symbols are `getEdgeKindName`, `NullPointerContent`, `PointerJumpStubContent`, `ReentryTrampolineContent`, `GOTTableManager::registerExistingEntries`, `PLTTableManager::registerExistingEntries`, `createEmptyPointerSigningFunction`, and `lowerPointer64AuthEdgesToSigningFunction`. Dependencies include `aarch64.h`, `BinaryStreamWriter`, Orc allocation actions, and generic JITLink section/block APIs. Risks/study notes: pointer-auth lowering rewrites `Pointer64Authenticated` edges into runtime signing code plus `KeepAlive`, assumes a specific encoded-addend bit layout, skips `NoAlloc` sections, and sizes the signing function conservatively rather than exactly.
