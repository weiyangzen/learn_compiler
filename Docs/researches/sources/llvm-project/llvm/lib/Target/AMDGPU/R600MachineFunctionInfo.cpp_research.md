# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/R600MachineFunctionInfo.cpp

Source group: `group-006454-a85864afe46f`
Grouped report: `Docs/researches/groups/group-006454-a85864afe46f_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/R600MachineFunctionInfo.cpp`
Purpose: trivial constructor definition for target-specific machine-function info. Important symbols: `R600MachineFunctionInfo::R600MachineFunctionInfo(const Function&, const R600Subtarget*)` forwarding to `AMDGPUMachineFunctionInfo`. Integration/risk: only useful together with the header and `R600TargetMachine::createMachineFunctionInfo`; no behavior beyond base initialization is visible here.
