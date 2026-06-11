# Research: sources/llvm-project/llvm/include/llvm/CodeGen/LiveRegUnits.h

Source group: `group-006174-b1a454626014`
Grouped report: `Docs/researches/groups/group-006174-b1a454626014_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/LiveRegUnits.h`
- Purpose: bitvector-based set of register units for liveness-style tracking, simpler and lower-level than `LivePhysRegs`.
- Important API: `addReg`, `addRegMasked`, `removeReg`, `removeRegsNotPreserved`, `addRegsInMask`, `available`, `stepBackward`, `accumulate`, `addLiveIns`, `addLiveOuts`, plus static `accumulateUsedDefed` and `phys_regs_and_masks`.
- Dependencies/integration: uses `TargetRegisterInfo`, regunit iterators, lane masks, bundled operand iteration; suitable for local scans and register-usage aggregation.
- Risks/study notes: unlike `LivePhysRegs`, this is unit-level only and does not preserve richer alias semantics; regmask handling is ABI-relevant because masks encode preserved/clobbered physical state.
