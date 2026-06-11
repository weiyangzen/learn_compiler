# Research: sources/llvm-project/llvm/lib/CodeGen/CriticalAntiDepBreaker.cpp

Source group: `group-006276-61dee189d845`
Grouped report: `Docs/researches/groups/group-006276-61dee189d845_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/CriticalAntiDepBreaker.cpp`
- Purpose: implements post-register-allocation anti-dependence breaking along a scheduling region’s critical path by renaming physical registers when safe.
- Important symbols: `CriticalAntiDepBreaker::StartBlock`, `Observe`, `PrescanInstruction`, `ScanInstruction`, `BreakAntiDependencies`, `isNewRegClobberedByRefs`, `findSuitableFreeRegister`, and helper `CriticalPathStep`.
- Dependencies: machine scheduling (`SUnit`, `SDep`, `ScheduleDAG`), machine liveness state (`MachineInstr`, `MachineOperand`, `MachineRegisterInfo`), target register/instruction metadata (`TargetRegisterInfo`, `TargetInstrInfo`, `RegisterClassInfo`), and debug-value updating from the base anti-dep framework.
- Integration role: used by post-RA scheduling to shorten the critical path heuristically instead of globally renaming everywhere. It tracks live physregs bottom-up with `KillIndices`, `DefIndices`, `Classes`, `RegRefs`, and `KeepRegs`.
- Safety policy is conservative: ignores debug/kill pseudos, avoids calls/predicated/special-reg-allocation instructions, rejects tied/aliased/multi-class live ranges, forbids non-allocatable regs, and refuses renames if the prospective replacement is clobbered, overlaps forbidden defs, or would recreate the same anti-dep immediately.
- Risks: correctness depends on liveness reconstruction being conservative enough after rescheduling. The code explicitly compensates for stale region boundaries in `Observe`, but subtle target behaviors like predication, regmasks, early-clobbers, inline asm, and tied operands remain high-risk areas.
- Study notes: the “last replacement register” heuristic is important; it prevents repeatedly renaming `A` to the same `B` and recreating anti-dependencies farther up the same path.
