# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/SIOptimizeExecMaskingPreRA.cpp

Source group: `group-006461-059549c4fb5c`
Grouped report: `Docs/researches/groups/group-006461-059549c4fb5c_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SIOptimizeExecMaskingPreRA.cpp`
- Purpose: pre-register-allocation exec-mask peephole pass aimed at reducing register pressure and cleaning conservative control-flow lowering patterns before RA.
- Important symbols: `optimizeVcndVcmpPair()` folds `V_CNDMASK` + `V_CMP_NE` + `S_AND exec` into `S_ANDN2`; `optimizeElseBranch()` removes redundant `S_AND exec, savedexec` before `S_XOR_term`; `isDefBetween()` uses `LiveIntervals` to protect against moving values across live defs.
- Additional behavior: removes dead instructions backwards from `S_ENDPGM` when they have no side effects; folds single-use `COPY exec` into direct use of `exec`.
- Dependencies: `LiveIntervals`, `MachineRegisterInfo`, `GCNSubtarget`, `LaneMaskConstants`, and AMDGPU opcode metadata. This pass requires `LiveIntervalsWrapperPass` in legacy PM and fetches `LiveIntervalsAnalysis` in new PM.
- Integration role: early machine optimization before RA so later allocation sees shorter live ranges and fewer temporary exec copies.
- Risks/study notes: this pass mutates instructions while manually updating `LiveIntervals`; most complexity is in keeping interval maps consistent. It assumes SSA-like reasoning in several places and avoids transformations around PHI-sensitive ranges.
