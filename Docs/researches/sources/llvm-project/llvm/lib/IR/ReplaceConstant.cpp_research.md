# Research: sources/llvm-project/llvm/lib/IR/ReplaceConstant.cpp

Source group: `group-006352-19aa634f9542`
Grouped report: `Docs/researches/groups/group-006352-19aa634f9542_research.md`

## `sources/llvm-project/llvm/lib/IR/ReplaceConstant.cpp`
Purpose: utility to expand constant expressions/aggregates into explicit instructions at use sites. Important symbols: `convertUsersOfConstantsToInstructions`, `isExpandableUser`, and `expandUser`, with special cases for `ConstantExpr`, struct/array aggregates via `InsertValueInst`, and vectors via `InsertElementInst`.
Dependencies/integration: used by transforms needing instruction form instead of constant users; interacts with dominance by choosing insertion points per instruction/phi incoming block. Risks/study notes: caching expanded instructions per `(Constant*, BasicBlock*)` avoids duplicating expansions within a block, especially for PHIs, but new instructions are recursively added back to the worklist.
