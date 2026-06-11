# Research: sources/llvm-project/llvm/lib/Target/ARM/ARMLoadStoreOptimizer.cpp

Source group: `group-006482-0c67b1b72eab`
Grouped report: `Docs/researches/groups/group-006482-0c67b1b72eab_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/ARMLoadStoreOptimizer.cpp`
- Purpose: defines two ARM backend machine passes for load/store peepholes. `ARMLoadStoreOpt` runs post-register-allocation and merges/scalars folds memory ops into `LDM/STM`, `LDRD/STRD`, updating/pre/post-indexed forms, and some return/branch cleanups. `ARMPreAllocLoadStoreOpt` runs pre-RA to reschedule loads/stores and distribute increments so later combines are possible.
- Important symbols/config:
  - Stats: `NumLDMGened`, `NumSTMGened`, `NumLDRDFormed`, `NumLdStMoved`, etc. expose transformation counts.
  - CLI knobs: `arm-assume-misaligned-load-store` disables aggressive combines on potentially misaligned accesses; `arm-prera-ldst-opt-reorder-limit` caps motion.
  - Core helpers: `getMemoryOpOffset`, `getLoadStoreMultipleOpcode`, `FormCandidates`, `MergeOpsUpdate`, `MergeBaseUpdateLoadStore`, `MergeBaseUpdateLSMultiple`, `MergeBaseUpdateLSDouble`, `FixInvalidRegPairOp`.
  - Data structures: `MemOpQueueEntry` groups same-base ops by offset; `MergeCandidate` tracks mergeable chains and insertion point.
- Dependencies:
  - Heavy use of `MachineInstr`, `MachineBasicBlock`, `MachineMemOperand`, `LiveRegUnits`, `RegisterClassInfo`, `MachineDominatorTree`, `AliasAnalysis`, `ARMAddressingModes`, `ARMSubtarget`, `ARMFunctionInfo`.
  - Correctness depends on ARM/Thumb opcode encodings, predicate handling, liveness, legal immediate encodings, and memory operand metadata.
- Integration role:
  - Post-RA pass requires `NoVRegs`; works after register allocation where physical register ordering/kills are known.
  - Pre-RA pass depends on AA and machine dominators; it creates `LDRD/STRD` candidates and reorders memory ops to improve later post-RA combining.
  - Also updates function state via `ARMFrameLowering::updateLRRestored` when `bx lr` is folded into `ldm`.
- Risks:
  - Many target-specific legality edges: Thumb1 writeback/CPSR clobbering, Cortex-M3 `LDRD` erratum 602117, VFP/MVE addressing constraints, SP/PC restrictions, alignment/atomic/volatile rejection.
  - Debug/liveness subtleties are explicit: `PR21029` workaround forces Thumb1 base reset at block end; pre-RA rescheduling has a substantial DBG_VALUE/DBG_VALUE_LIST relocation repair path.
  - Transformations rely on single-memoperand/simple alignment assumptions; missing or conservative metadata blocks optimization.
- Study notes:
  - Read in phases: memory-op classification -> candidate formation -> merge materialization -> base-update folding -> repair/special cases.
  - The file contains both profitability and legality logic; many early exits are correctness guards, not missed implementation.
  - The pre-RA `DistributeIncrements` path is separate from merge formation and targets post-index/pre-index style generation, including MVE memory ops.
