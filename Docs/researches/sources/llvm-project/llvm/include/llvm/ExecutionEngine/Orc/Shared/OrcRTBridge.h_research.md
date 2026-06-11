# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/Shared/OrcRTBridge.h

Source group: `group-006193-18a95d7e13c3`
Grouped report: `Docs/researches/groups/group-006193-18a95d7e13c3_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/Shared/OrcRTBridge.h`
Purpose: declares the symbol names and SPS signatures that bridge ORC host code to ORC runtime wrapper functions. Important symbols/config: string constants for dylib manager, memory manager, shared-memory mapper, memory read/write wrappers, EH-frame/GDB actions, and run-as-main helpers; plus signature typedefs like `SPSSimpleExecutorMemoryManagerReserveSignature`. Dependencies/integration: this file is the ABI contract between ORC layers and runtime-side wrapper implementations. Risks/study notes: symbol-name stability matters; mismatches here break bootstrap/remote calls at runtime rather than compile time.
