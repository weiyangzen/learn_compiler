# Research: sources/llvm-project/llvm/include/llvm/MCA/InstrBuilder.h

Source group: `group-006223-605db496d27b`
Grouped report: `Docs/researches/groups/group-006223-605db496d27b_research.md`

## `sources/llvm-project/llvm/include/llvm/MCA/InstrBuilder.h`
Purpose: constructs `mca::Instruction` objects and reusable `InstrDesc` descriptors from `MCInst` plus subtarget scheduling data. Important symbols: descriptor caches keyed by opcode/sched class or instruction hash, variant/custom descriptor storage, `RecycledInstErr`, `getVariantSchedClassID`, `populateReads/Writes`, `verifyInstrDesc`, and `createInstruction`. Dependencies: MC layer (`MCInstrInfo`, `MCInstrAnalysis`, `MCRegisterInfo`, `MCSubtargetInfo`), `CustomBehaviour`, `Instruction.h`, `Support.h`, LLVM `Error/Expected`. Integration role: front-end bridge from decoded machine instruction to pipeline-ready model, including custom instrumentation and recycled instruction support. Risks/study notes: descriptor reuse depends on sched-class stability and variant hashing; custom descriptors are explicitly non-reusable, which matters for memory growth and correctness.
