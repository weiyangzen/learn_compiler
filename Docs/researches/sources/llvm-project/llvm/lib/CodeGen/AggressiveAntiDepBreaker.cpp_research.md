# Research: sources/llvm-project/llvm/lib/CodeGen/AggressiveAntiDepBreaker.cpp

Source group: `group-006268-2def6c5f0b20`
Grouped report: `Docs/researches/groups/group-006268-2def6c5f0b20_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/AggressiveAntiDepBreaker.cpp`
Implements aggressive post-RA anti-dependence breaking by walking machine instructions bottom-up, tracking live ranges/groups in `AggressiveAntiDepState`, finding anti/output deps in `SUnit` graphs, and renaming physical registers when safe. Important pieces are `StartBlock`, `Observe`, `BreakAntiDependencies`, `GetPassthruRegs`, `HandleLastUse`, `FindSuitableFreeRegisters`, and the critical-path filter via `CriticalPathRCs`; dependencies are deep in MachineInstr/RegisterInfo/ScheduleDAG. Risks/study notes: correctness is constraint-heavy and conservative around calls, inline asm, predication, early-clobber, subregs, and ABI regs; there are FIXME comments for subregister grouping and predicated kill imprecision, and the pass rewrites historical operands/debug values in place.
