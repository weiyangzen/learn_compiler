# Research: sources/llvm-project/llvm/lib/CodeGen/FuncletLayout.cpp

Source group: `group-006277-51a990bc2a7b`
Grouped report: `Docs/researches/groups/group-006277-51a990bc2a7b_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/FuncletLayout.cpp`
- Purpose: reorders machine basic blocks so funclet-associated blocks become contiguous.
- Important symbols/config: `getEHScopeMembership(F)` provides per-block funclet IDs; `MachineFunction::sort()` reorders by that integer.
- Dependencies: uses EH analysis helpers and requires `NoVRegs` machine-function property.
- Integration role: machine pass for funclet-based EH personalities before outlined funclet emission.
- Risks: pass conservatively returns `true` whenever membership is non-empty, even if sort order was already unchanged; correctness depends on `getEHScopeMembership()` being appropriate for the target personality.
- Study notes: intentionally simple; it does no profile-aware placement, only contiguous grouping by EH scope ID.
