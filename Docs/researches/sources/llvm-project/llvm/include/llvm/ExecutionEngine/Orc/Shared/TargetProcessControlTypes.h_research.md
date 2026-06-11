# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/Shared/TargetProcessControlTypes.h

Source group: `group-006193-18a95d7e13c3`
Grouped report: `Docs/researches/groups/group-006193-18a95d7e13c3_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/Shared/TargetProcessControlTypes.h`
Purpose: declares shared data types for target-process memory allocation/finalization and low-level memory writes. Important symbols/config: `RemoteAllocGroup`, `FinalizeRequest`, `SharedMemoryFinalizeRequest`, `UIntWrite` variants, `BufferWrite`, `PointerWrite`, and associated SPS traits. Dependencies/integration: this is the payload schema for EPC memory-manager and shared-memory-mapper wrapper calls. Risks/study notes: `RemoteAllocGroup` explicitly rejects `MemLifetime::NoAlloc`; the wire encoding is compact bit-based, so any extension to `MemProt`/lifetime semantics is ABI-sensitive.
