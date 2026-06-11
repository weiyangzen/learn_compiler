# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/R600MachineFunctionInfo.h

Source group: `group-006454-a85864afe46f`
Grouped report: `Docs/researches/groups/group-006454-a85864afe46f_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/R600MachineFunctionInfo.h`
Purpose: declares the per-`MachineFunction` info object for R600. Important symbols: final class `R600MachineFunctionInfo : AMDGPUMachineFunctionInfo`, constructor taking `Function` and `R600Subtarget`, plus public field `unsigned CFStackSize;`. Integration/risk: instantiated by the target machine allocator path; `CFStackSize` is declared but not initialized here, so safe use depends on writers elsewhere.
