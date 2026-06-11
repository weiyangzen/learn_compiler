# Research: sources/llvm-project/llvm/include/llvm/CodeGen/LiveVariables.h

Source group: `group-006174-b1a454626014`
Grouped report: `Docs/researches/groups/group-006174-b1a454626014_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/LiveVariables.h`
- Purpose: older sparse live-variable analysis for virtual regs and allocatable physregs, tracking kills/deads rather than full interval geometry.
- Important API: `VarInfo` with `AliveBlocks` and `Kills`; update helpers like `recomputeForSingleDefVirtReg`, `replaceKillInstruction`, add/remove killed/dead markers, `HandleVirtRegDef/Use`, `isLiveIn`, `isLiveOut`, `addNewBlock`.
- Dependencies/integration: depends on SSA/dominance assumptions for vregs, local block analysis for physregs, and stores per-vreg state in an `IndexedMap`.
- Risks/study notes: PHI semantics are intentionally special-cased and easy to misread; this is less expressive than `LiveIntervals`, so consumers need to know whether kill/dead info is sufficient.
