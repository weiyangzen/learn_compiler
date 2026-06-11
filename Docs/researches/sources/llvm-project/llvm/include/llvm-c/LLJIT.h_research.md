# Research: sources/llvm-project/llvm/include/llvm-c/LLJIT.h

Source group: `group-006149-3ba83ecd20c5`
Grouped report: `Docs/researches/groups/group-006149-3ba83ecd20c5_research.md`

## `sources/llvm-project/llvm/include/llvm-c/LLJIT.h`
- Purpose: C bindings for ORC v2 `LLJIT`, positioned as a simpler MCJIT-like ORC interface.
- Important symbols/config: builder/instance refs (`LLVMOrcLLJITBuilderRef`, `LLVMOrcLLJITRef`), builder customization via `LLVMOrcLLJITBuilderSetJITTargetMachineBuilder` and object-linking-layer creator callback, lifecycle APIs (`LLVMOrcCreateLLJIT`, `LLVMOrcDisposeLLJIT`), module/object addition, lookup, and accessors for session, dylib, layers, triple, and datalayout.
- Dependencies/integration: depends on `Error.h`, `Orc.h`, `TargetMachine.h`, `Types.h`; it is a convenience layer over ORC primitives rather than an isolated subsystem.
- Risks/study notes: comments explicitly mark the API experimental and unstable. Ownership transfers are pervasive: builder, `ThreadSafeModule`, and object buffers become owned by LLJIT on success, so caller lifetime mistakes are easy.
