# Research: sources/llvm-project/llvm/include/llvm/Transforms/Utils/ControlFlowUtils.h

Source group: `group-006246-7bfbddad1351`
Grouped report: `Docs/researches/groups/group-006246-7bfbddad1351_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/ControlFlowUtils.h`
- Purpose: declares a “control-flow hub” builder that reroutes multiple branches through synthesized guard blocks and partially repairs PHIs.
- Important symbols/config: `ControlFlowHub`, nested `BranchDescriptor`, `addBranch`, `finalize(DTU, GuardBlocks, Prefix, MaxControlFlowBooleans)`.
- Dependencies/integration: works with `BasicBlock`, `DomTreeUpdater`; assumes direct `br` terminators only.
- Risks/study notes: header explicitly documents SSA breakage beyond PHI-edge rewrites and leaves full SSA restoration to the caller; also asserts unsupported control flow like `indirectbr`, `switch`, `callbr`.
