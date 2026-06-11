# Research: sources/llvm-project/llvm/include/llvm/Analysis/ConstantFolding.h

Source group: `group-006157-66d4ecd9bbca`
Grouped report: `Docs/researches/groups/group-006157-66d4ecd9bbca_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/ConstantFolding.h`
- Purpose: declares constant-folding helpers beyond `ConstantExpr`, especially folds that need `DataLayout`, target library knowledge, or instruction context.
- Important symbols: global-offset query `IsConstantOffsetFromGlobal`, general folders `ConstantFoldInstruction`, `ConstantFoldConstant`, `ConstantFoldInstOperands`, compare/unary/binary/FP/cast/integer-cast/load/call-specific folders, denormal handling `FlushFPConstant`, math-side-effect query `isMathLibCallNoop`, byte-array/global readers, and lossless inverse-cast helpers with `PreservedCastFlags`.
- Dependencies/integration: heavily depends on IR constants/types/instructions, `DataLayout`, `TargetLibraryInfo`, intrinsic IDs. This is shared infrastructure for simplifiers, InstCombine, SCCP, global opt, etc.
- Risks: some folds are explicitly nondeterministic for NaN-like cases unless all uses are replaced; folding loads/calls is limited by semantic visibility, target env, and denormal modes. Callers must pass the right `Instruction`/function context for FP/environment-sensitive folds.
- Study notes: `ConstantFoldInstOperands` is the general entry point when an instruction shape is known but operand values are substituted.
