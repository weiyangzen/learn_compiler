# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUAlwaysInlinePass.cpp

Source group: `group-006429-e4d07297ba6c`
Grouped report: `Docs/researches/groups/group-006429-e4d07297ba6c_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUAlwaysInlinePass.cpp`
Purpose: module pass that forces inlining policy for AMDGPU, especially around unsupported calls and LDS usage, and optionally stress-tests call handling by forcing `noinline`. Important symbols/configuration: hidden flag `-amdgpu-stress-function-calls`, `recursivelyVisitUsers`, `alwaysInlineImpl`, and the checks on `AMDGPUTargetMachine::EnableFunctionCalls` / `EnableLowerModuleLDS`; it also rewrites eligible `GlobalAlias` users to direct function uses. Integration/risk/study notes: the pass intentionally strips `NoInline` in some cases and force-marks functions `AlwaysInline`, so the key risk is policy override rather than algorithmic complexity; this is clearly positioned as backend-motivated ABI/codegen control.
