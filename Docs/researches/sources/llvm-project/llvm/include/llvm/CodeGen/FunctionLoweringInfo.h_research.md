# Research: sources/llvm-project/llvm/include/llvm/CodeGen/FunctionLoweringInfo.h

Source group: `group-006170-a005512941d0`
Grouped report: `Docs/researches/groups/group-006170-a005512941d0_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/FunctionLoweringInfo.h`
- Purpose: central per-function state for lowering LLVM IR into MIR/SelectionDAG data structures.
- Important symbols: stores function-global mappings and lowering artifacts: `MBBMap`, `ValueMap`, lazy `VirtReg2Value`, statepoint relocation maps, alloca/byval frame indices, arg debug values, `RegFixups`, reusable statepoint stack slots, insertion state (`MBB`, `InsertPt`), `LiveOutInfo`, visited blocks, PHI update queue, EH virtual regs, call-site index, preprocessed debug declares.
- Dependencies/integration: used by instruction selectors/lowerers (`FastISel`, SelectionDAG, GlobalISel-related call lowering); depends on IR, machine CFG, known-bits, uniformity info, branch probabilities, target lowering.
- Risks/study notes: this is a high-value state hub with many cross-phase invariants; lazy reverse mapping and live-out facts can go stale if mishandled; statepoint relocation bookkeeping and PHI/live-out invalidation are particularly subtle.
