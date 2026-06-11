# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUAsanInstrumentation.cpp

Source group: `group-006429-e4d07297ba6c`
Grouped report: `Docs/researches/groups/group-006429-e4d07297ba6c_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUAsanInstrumentation.cpp`
Purpose: provides AMDGPU-specific helper routines used by ASan instrumentation to size redzones, instrument addresses, emit report paths, and discover memory operands across ordinary instructions and AMDGPU intrinsics. Important symbols: `getRedzoneSizeForGlobal`, `instrumentAddress`, `instrumentAddressImpl`, `genAMDGPUReportBlock`, `generateCrashCode`, and `getInterestingMemoryOperands`; dependencies include AMDGPU intrinsics such as `amdgcn_ballot` / `amdgcn_unreachable`, VP intrinsics, masked-memory intrinsics, and LLVM ASan utility types. Integration/risk/study notes: the fast path assumes fixed, power-of-two-sized accesses, while unusual/scalable cases fall back to byte-endpoint checking; `UseCalls` is threaded through but not used in the visible implementation, which is a good detail to verify when tracing higher-level instrumentation policy.
