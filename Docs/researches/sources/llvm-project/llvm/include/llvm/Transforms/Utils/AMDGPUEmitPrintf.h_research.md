# Research: sources/llvm-project/llvm/include/llvm/Transforms/Utils/AMDGPUEmitPrintf.h

Source group: `group-006245-9b7ceee46d36`
Grouped report: `Docs/researches/groups/group-006245-9b7ceee46d36_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/AMDGPUEmitPrintf.h`
Purpose: declares AMDGPU-specific lowering helper for `printf`. Key symbols: `emitAMDGPUPrintfCall(IRBuilder<>&, ArrayRef<Value*>, bool isBuffered) -> Value*`. Dependencies: `IRBuilder`, LLVM ABI annotation. Integration: utility, not a pass, for transforming device-side `printf` into AMDGPU library calls. Risks/study notes: target/runtime ABI is external and important; `isBuffered` is the only visible policy switch.
