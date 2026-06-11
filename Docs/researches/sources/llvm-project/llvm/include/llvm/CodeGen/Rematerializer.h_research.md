# Research: sources/llvm-project/llvm/include/llvm/CodeGen/Rematerializer.h

Source group: `group-006178-db9101afa833`
Grouped report: `Docs/researches/groups/group-006178-db9101afa833_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/Rematerializer.h`
Provides a substantial MIR-level rematerialization framework. Important symbols are `Rematerializer`, nested `Reg`, `Listener`, `DependencyReuseInfo`, rollback-capable `Rollbacker`, and APIs for analyzing candidates, rematerializing to regions/positions, transferring users, deleting unused DAG nodes, and batching `LiveIntervals` updates; dependencies include `LiveIntervals`, MRI, TII/TRI, `MachineBasicBlock`, and scheduler-like region boundaries. Integration role: targeted rematerialization of single-def virtual-register DAGs with region-aware use tracking and rollback support. Risks/study notes: handles are stable but `Reg&` references are not, region constraints are strict/non-overlapping, deletion/remat side effects are recursive, and correctness depends on delayed LIS repair via `updateLiveIntervals()`.
