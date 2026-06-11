# Research: sources/llvm-project/llvm/lib/ExecutionEngine/Orc/RTDyldObjectLinkingLayer.cpp

Source group: `group-006337-b8dda52874ca`
Grouped report: `Docs/researches/groups/group-006337-b8dda52874ca_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/Orc/RTDyldObjectLinkingLayer.cpp`
Purpose: ORC `ObjectLayer` implementation backed by `RuntimeDyld`, handling object parsing, symbol claiming, linking, emission, event listeners, and resource lifetime. Key pieces are `JITDylibSearchOrderResolver`, `emit`, `onObjLoad`, `onObjEmit`, and resource hooks `handleRemoveResources` / `handleTransferResources`; behavior is shaped by flags like `AutoClaimObjectSymbols`, `OverrideObjectFlags`, `ProcessAllSections`, plus `NotifyLoaded` / `NotifyEmitted`. Dependencies include ORC core types, `object::ObjectFile`, COFF-specific handling, `jitLinkForORC`, and `RuntimeDyld::MemoryManager`; integration role is bridging ORC materialization responsibilities to legacy runtime relocation/linking. Risks/study notes: many failure paths must report and fail materialization cleanly; weak/global/internal symbol handling is subtle, especially COFF COMDAT alias logic and deferred memory-manager ownership via resource keys.
