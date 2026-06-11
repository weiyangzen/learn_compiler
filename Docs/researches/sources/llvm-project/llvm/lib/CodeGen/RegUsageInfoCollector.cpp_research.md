# Research: sources/llvm-project/llvm/lib/CodeGen/RegUsageInfoCollector.cpp

Source group: `group-006300-4bfad6f00929`
Grouped report: `Docs/researches/groups/group-006300-4bfad6f00929_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/RegUsageInfoCollector.cpp`
- Purpose: producer side of interprocedural register allocation metadata; computes per-function physical-register usage masks after register allocation.
- Important symbols/config: statistic `NumCSROpt`; helper `isCallableFunction`; worker `RegUsageInfoCollector::run`; `computeCalleeSavedRegs`; legacy and new-PM pass wrappers around `PhysicalRegisterUsageInfo`.
- Dependencies: `MachineRegisterInfo`, `MachineOperand` regmask encoding, `TargetFrameLowering`, `TargetRegisterInfo`, and module-scoped `PhysicalRegisterUsageInfo`.
- Integration role: scans a fully formed `MachineFunction`, derives a regmask where clobbered/defined physical registers are cleared, and stores that mask for later callsite propagation.
- Risks: analysis is skipped for non-callable calling conventions and dead/no-caller functions, so coverage is intentionally incomplete; comments mention “fully saved superregs” but the visible helper only adds subregs beyond target-provided saves; alias handling uses register aliases rather than regunits in the main scan and is marked with a `FIXME`.
- Study notes: understand the mask convention first: bits start as all-ones, then clobbered regs and aliases are cleared; intra-call clobbered registers are also force-cleared before per-register scanning.
