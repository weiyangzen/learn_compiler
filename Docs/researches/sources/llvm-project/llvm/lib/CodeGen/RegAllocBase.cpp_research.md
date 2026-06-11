# Research: sources/llvm-project/llvm/lib/CodeGen/RegAllocBase.cpp

Source group: `group-006299-59fe8ef2eeda`
Grouped report: `Docs/researches/groups/group-006299-59fe8ef2eeda_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/RegAllocBase.cpp`
- Purpose: common driver for LiveInterval-based register allocators; owns the allocation loop, queue seeding, failure handling, and post-spill cleanup.
- Important symbols:
  - `init`, `seedLiveRegs`, `allocatePhysRegs`, `postOptimization`, `cleanupFailedVReg`, `enqueue`, `getErrorAssignment`.
  - Global knob: `VerifyRegAlloc` wired to `RegAllocBase::VerifyEnabled`.
- Configuration/behavior:
  - `seedLiveRegs` enqueues every nonempty virtual register interval.
  - `allocatePhysRegs` repeatedly dequeues, invalidates `LiveRegMatrix` queries, calls subclass `selectOrSplit`, assigns chosen physregs, and enqueues split children.
  - `AvailablePhysReg == ~0u` signals hard allocation failure; code diagnoses but keeps compilation going via `cleanupFailedVReg`.
- Dependencies:
  - `VirtRegMap`, `LiveIntervals`, `LiveRegMatrix`, `MachineRegisterInfo`, `Spiller`, `RegisterClassInfo`, LLVM diagnostics/timers/stats.
- Integration role:
  - Shared skeleton used by `RABasic` and `RAGreedy`; subclasses only provide queue policy, spilling strategy, and `selectOrSplit`.
  - Centralizes error recovery so allocators can preserve valid MIR even after failure.
- Risks:
  - Failure cleanup intentionally degrades correctness metadata by forcing uses `undef`; this is survivability logic, not optimization-quality logic.
  - Queueing assumes subclasses tolerate intervals becoming empty or changed after spilling/splitting.
- Study notes:
  - The main extension seam is `selectOrSplit`; most allocator behavior differences sit above this file.
  - `postOptimization` also removes deferred dead remat instructions collected during spilling.
