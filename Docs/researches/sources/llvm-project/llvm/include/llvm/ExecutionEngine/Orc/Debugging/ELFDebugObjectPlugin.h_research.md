# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/Debugging/ELFDebugObjectPlugin.h

Source group: `group-006191-62c55a52dfc3`
Grouped report: `Docs/researches/groups/group-006191-62c55a52dfc3_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/Debugging/ELFDebugObjectPlugin.h`
Implements ELF debugger support as an `ObjectLinkingLayer::Plugin` that creates and manages separate debug-object allocations, optionally only when real debug sections exist, and optionally auto-registers them with the debugger. Key members are `PendingObjs`, `RegisteredObjs`, `RegistrationAction`, and options `RequireDebugSections` / `AutoRegisterCode`; dependencies include JITLink, object-linking, executor addresses, memory utilities, and target triples. The risks are explicit: extra allocations/lifetime management, synchronization across materialization and resource removal, and performance overhead if debug objects are emitted broadly.
