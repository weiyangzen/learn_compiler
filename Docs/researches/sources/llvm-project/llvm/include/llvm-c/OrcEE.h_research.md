# Research: sources/llvm-project/llvm/include/llvm-c/OrcEE.h

Source group: `group-006149-3ba83ecd20c5`
Grouped report: `Docs/researches/groups/group-006149-3ba83ecd20c5_research.md`

## `sources/llvm-project/llvm/include/llvm-c/OrcEE.h`
- Purpose: ORC utilities specifically tied to `ExecutionEngine`/RuntimeDyld-style object linking.
- Important symbols/config: constructors for object-linking layers backed by in-process memory manager, `SectionMemoryManager`, reserve-allocation mode, or MCJIT-memory-manager-like callbacks; `LLVMOrcRTDyldObjectLinkingLayerRegisterJITEventListener`.
- Dependencies/integration: combines `Error.h`, `ExecutionEngine.h`, `Orc.h`, `TargetMachine.h`, `Types.h`; this is the bridge for migrating older MCJIT-style allocation hooks into ORC-based stacks.
- Risks/study notes: comments explicitly warn that registering a JIT event listener requires the layer to actually be an `RTDyldObjectLinkingLayer`; otherwise behavior is undefined. Callback contracts differ slightly from MCJIT and create per-object contexts, which affects teardown assumptions.
