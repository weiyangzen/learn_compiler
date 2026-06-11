# Research: sources/llvm-project/llvm/lib/CodeGen/ModuloSchedule.cpp

Source group: `group-006297-f6d05d29e448`
Grouped report: `Docs/researches/groups/group-006297-f6d05d29e448_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/ModuloSchedule.cpp`
Purpose: implements software-pipelined loop expansion for `ModuloSchedule`, with three expansion strategies: the classic `ModuloScheduleExpander`, the kernel-rewrite/peeling-based `PeelingModuloScheduleExpander`, and an MVE-oriented unrolled expander `ModuloScheduleExpanderMVE`. It also contains a test pass and annotator for schedule metadata.

Important symbols/configuration: `SwapBranchTargetsMVE` alters conditional-branch target ordering for the MVE path; helpers `getPhiRegs`, `getInitPhiReg`, `getLoopPhiReg` decode loop PHIs; `ModuloScheduleExpander::expand/generatePipelinedLoop/generateProlog/generateEpilog/generateExistingPhis/generatePhis` do the core CFG cloning and SSA repair; `KernelRewriter` rewrites a kernel block in-place to match schedule stage ordering; `EliminateDeadPhis` and `KernelOperandInfo` support the peeling implementation and self-validation; `ModuloScheduleTest` parses post-instr symbols like `Stage-%d_Cycle-%d`, builds a `ModuloSchedule`, expands it, then cleans up.

Dependencies: heavily coupled to `MachineFunction`, `MachineBasicBlock`, `MachineInstr`, `MachineRegisterInfo`, `LiveIntervals`, target hooks in `TargetInstrInfo`, loop analysis via `analyzeLoopForPipelining`, and memory-offset queries (`getMemOperandWithOffset`, `getIncrementValue`, `getBaseAndOffsetPosition`). The code mutates CFG, PHIs, virtual registers, and live interval maps together.

Integration role: this is the backend lowering step that turns an abstract modulo schedule into executable machine CFG with prolog/kernel/epilog blocks, repaired loop exits, branch conditions, register renaming, and memory-offset adjustment. The peeling expander appears to be a newer correctness-oriented alternative, with `validateAgainstModuloScheduleExpander()` comparing its kernel against the classic expander.

Risks: very stateful code with many stage-number conventions, `VRMap`/`VRMapPhi` index arithmetic, PHI special cases, and direct `LiveIntervals` maintenance; several paths rely on target analyzability and assertions; memory operand updating is conservative when delta cannot be computed and explicitly does not support scalable offsets; MVE `canApply()` intentionally rejects many loop/phi shapes.

Study notes: follow control flow in this order: schedule metadata -> kernel rewrite/cloning -> PHI generation/renaming -> branch fixups -> dead cleanup. The peeling path is structurally easier to reason about than the classic path because it first builds a “correct” kernel then peels/filters stages. The test pass at the bottom is the clearest entry point for understanding expected schedule annotations and expansion lifecycle.
