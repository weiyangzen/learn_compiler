# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/R600MachineScheduler.cpp

Source group: `group-006454-a85864afe46f`
Grouped report: `Docs/researches/groups/group-006454-a85864afe46f_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/R600MachineScheduler.cpp`
Purpose: custom machine scheduling strategy for R600 clause-oriented VLIW ALU/fetch scheduling. Important symbols: `R600SchedStrategy`, instruction classes `IDAlu/IDFetch/IDOther`, slot classes `AluT_X/Y/Z/W/XYZW/Trans`, heuristics in `pickNode`, `pickAlu`, `schedNode`, and register-class/slot assignment in `AssignSlot`; it depends on `ScheduleDAGMILive`, `R600InstrInfo`, `R600RegisterInfo`, subtarget flags like `hasCaymanISA()` and `getTexVTXClauseSize()`. Integration/risk: wired by `R600TargetMachine::createMachineScheduler`; heuristics are architecture-specific and stateful (`OccupiedSlotsMask`, clause limits, const-read checks), so incorrect liveness or regclass constraints can mis-schedule bundles or stress RA.
