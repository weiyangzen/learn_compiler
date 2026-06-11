# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/RTDyldObjectLinkingLayer.h

Source group: `group-006193-18a95d7e13c3`
Grouped report: `Docs/researches/groups/group-006193-18a95d7e13c3_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/RTDyldObjectLinkingLayer.h`
Purpose: declares an `ObjectLayer` implementation that links object files with `RuntimeDyld` for in-process ORC JIT use. Important symbols/config: `NotifyLoadedFunction`, `NotifyEmittedFunction`, `GetMemoryManagerFunction`, `setProcessAllSections`, `setOverrideObjectFlagsWithResponsibilityFlags`, and `setAutoClaimResponsibilityForObjectSymbols` expose policy knobs around section allocation, COFF symbol-flag overrides, and late symbol claiming. Dependencies/integration: it sits between ORC `MaterializationResponsibility` and `RuntimeDyld`, owns per-`ResourceKey` memory managers, and can notify `JITEventListener`s. Risks/study notes: the comments explicitly call out kludgy/temporary behavior, weaker diagnostics when auto-claiming symbols, and concurrency/resource-lifetime complexity around `MemMgrs` and `RTDyldLayerMutex`.
