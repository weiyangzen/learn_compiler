# Research: sources/llvm-project/llvm/include/llvm/CodeGen/AntiDepBreaker.h

Source group: `group-006168-ec7fd2703b6a`
Grouped report: `Docs/researches/groups/group-006168-ec7fd2703b6a_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/AntiDepBreaker.h`
- Purpose: interface for post-register-allocation anti-dependence breaking via register renaming.
- Important symbols: abstract lifecycle `StartBlock`, `BreakAntiDependencies`, `Observe`, `FinishBlock`; debug-update helpers `UpdateDbgValue` and `UpdateDbgValues`; factories `createAggressiveAntiDepBreaker`, `createCriticalAntiDepBreaker`.
- Dependencies/integration: operates on `MachineBasicBlock`, `MachineInstr`, `SUnit`, register-class info, and target subtarget data.
- Risks/study notes: debug-value updating is order-sensitive and depends on how `ScheduleDAGInstrs::buildSchedGraph` populated `DbgValues`; subclasses own the actual renaming heuristics.
