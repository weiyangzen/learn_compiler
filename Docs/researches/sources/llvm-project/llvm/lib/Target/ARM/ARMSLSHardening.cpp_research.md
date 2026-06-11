# Research: sources/llvm-project/llvm/lib/Target/ARM/ARMSLSHardening.cpp

Source group: `group-006483-70b0b19d7f61`
Grouped report: `Docs/researches/groups/group-006483-70b0b19d7f61_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/ARMSLSHardening.cpp`
- Purpose: machine-function hardening pass for straight-line speculation on ARM, plus thunk insertion support for indirect-call mitigation.
- Important symbols: `ARMSLSHardening`, `insertSpeculationBarrier`, `hardenReturnsAndBRs`, `hardenIndirectCalls`, `ConvertIndirectCallToIndirectJump`, the `SLSBLRThunks` table, `SLSBLRThunkInserter`, and `ARMIndirectThunks`.
- Dependencies: `ARMInstrInfo`, `ARMSubtarget`, `IndirectThunks` support, machine IR builders, pass-registration macros, and helper predicates like `isIndirectCall` / `isIndirectControlFlowNotComingBack`.
- Integration role: when subtarget hardening flags are enabled, it inserts end-of-basic-block speculation barriers after returns/indirect branches and rewrites indirect calls into direct calls to mode/register-specific thunks that perform `BX rN` plus a barrier.
- Risks: correctness relies on earlier codegen invariants, especially that hardened indirect calls do not use `R12` or `LR`; barrier insertion asserts the predecessor is already an unconditional terminator/barrier and rejects Thumb1-only mode; thunk materialization can overproduce all register variants for a mode rather than only used ones.
- Study notes: the thunk rewrite carefully preserves implicit call operands and extra call metadata, and thunk bodies intentionally force the conservative ISB/DSB form instead of using `SB` opportunistically.
