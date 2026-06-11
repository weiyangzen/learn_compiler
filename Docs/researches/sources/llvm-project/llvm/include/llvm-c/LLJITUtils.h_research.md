# Research: sources/llvm-project/llvm/include/llvm-c/LLJITUtils.h

Source group: `group-006149-3ba83ecd20c5`
Grouped report: `Docs/researches/groups/group-006149-3ba83ecd20c5_research.md`

## `sources/llvm-project/llvm/include/llvm-c/LLJITUtils.h`
- Purpose: extra LLJIT utility bindings, currently focused on debug-object support.
- Important symbols: `LLVMOrcLLJITEnableDebugSupport`.
- Dependencies/integration: builds directly on `LLJIT.h`; comment states extra link dependency on `libLLVMOrcDebugging.a`.
- Risks/study notes: debug support assumes the executor exposes `llvm_orc_registerJITLoaderGDBAllocAction`; this is an integration contract outside the header itself and a likely failure point in custom executors.
