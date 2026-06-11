# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/R600Subtarget.h

Source group: `group-006454-a85864afe46f`
Grouped report: `Docs/researches/groups/group-006454-a85864afe46f_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/R600Subtarget.h`
Purpose: declares the R600 subtarget, feature accessors, and target-component ownership. Important symbols: embedded `R600InstrInfo`, `R600FrameLowering`, `R600TargetLowering`, `InstrItineraryData`, generated feature booleans, and accessors like `hasCaymanISA`, `hasCFALUBug`, `hasVertexCache`, `getTexVTXClauseSize`, `enableMachineScheduler`, `enableSubRegLiveness`. Integration/risk: central capability API used by scheduler, packetizer, TTI, and target machine; note the explicit `enableMachineScheduler()` and subreg liveness requirements, which are prerequisites for several R600 custom passes.
