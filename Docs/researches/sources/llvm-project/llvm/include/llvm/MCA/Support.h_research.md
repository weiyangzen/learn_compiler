# Research: sources/llvm-project/llvm/include/llvm/MCA/Support.h

Source group: `group-006223-605db496d27b`
Grouped report: `Docs/researches/groups/group-006223-605db496d27b_research.md`

## `sources/llvm-project/llvm/include/llvm/MCA/Support.h`
Purpose: shared utility types/functions for MCA error handling, resource-mask computation, and throughput math. Important symbols: templated `InstructionError`, rational-like `ReleaseAtCycles`, `computeProcResourceMasks`, `getResourceStateIndex`, and `computeBlockRThroughput`. Dependencies: `MCSchedule.h`, ADTs, LLVM `Error`, math helpers. Integration role: resource masks here underpin `ResourceManager`; `ReleaseAtCycles` is used in event/resource reporting and pressure calculations. Risks/study notes: mask correctness is foundational because many components key directly off highest-set-bit conventions.
