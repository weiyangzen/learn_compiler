# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/R600TargetMachine.cpp

Source group: `group-006454-a85864afe46f`
Grouped report: `Docs/researches/groups/group-006454-a85864afe46f_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/R600TargetMachine.cpp`
Purpose: defines the R600 target machine, custom scheduler registration, legacy pass pipeline, and skeleton new-PM codegen builder. Important symbols: opts `r600-ir-structurize`, `r600-if-convert`, `amdgpu-function-calls`; `createR600MachineScheduler`; `R600PassConfig` adding `StructurizeCFG`, ISel, vector-reg merger, clause markers, if-conversion, clause merge, machine CFG structurizer, special-instr expansion, packetizer, and control-flow finalizer; `createMachineFunctionInfo` returning `R600MachineFunctionInfo`. Integration/risk: this is the pipeline spine; it disables function calls by default for R600, marks structured CFG required, and the new pass builder hooks are largely TODO, so legacy/new PM parity is incomplete in this snippet.
