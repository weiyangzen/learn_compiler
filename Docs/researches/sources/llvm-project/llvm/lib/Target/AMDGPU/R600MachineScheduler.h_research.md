# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/R600MachineScheduler.h

Source group: `group-006454-a85864afe46f`
Grouped report: `Docs/researches/groups/group-006454-a85864afe46f_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/R600MachineScheduler.h`
Purpose: interface for the custom R600 machine scheduler. Important symbols: `R600SchedStrategy` fields for DAG/TII/TRI/MRI, pending/available queues, ALU categorization enums, and helper method declarations such as `getInstKind`, `getAluKind`, `AttemptFillSlot`, `pickAlu`, `pickOther`. Integration/risk: paired with `ScheduleDAGMILive`; note the scheduler mutates register classes via `AssignSlot`, so header-level design already implies post-selection register shaping.
