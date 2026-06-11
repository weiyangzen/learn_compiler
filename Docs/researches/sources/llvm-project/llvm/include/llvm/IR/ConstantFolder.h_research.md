# Research: sources/llvm-project/llvm/include/llvm/IR/ConstantFolder.h

Source group: `group-006198-c29000c69479`
Grouped report: `Docs/researches/groups/group-006198-c29000c69479_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/ConstantFolder.h`
- Implements `llvm::ConstantFolder`, an `IRBuilderFolder` policy object that performs minimal target-independent folding during IRBuilder construction.
- Most overrides follow the same pattern: if all relevant operands are `Constant`, either build a `ConstantExpr` when desirable/supported or call a `ConstantFold*` routine; otherwise return `nullptr` so IRBuilder emits instructions normally.
- Notable choices: `FoldGEP` only folds if source element type is supported and every index is constant; `FoldBinaryIntrinsic` intentionally returns `nullptr` and directs callers toward `TargetFolder` or `InstSimplifyFolder`.
- Cast/conversion helpers `CreatePointerCast` and `CreatePointerBitCastOrAddrSpaceCast` always produce `ConstantExpr`.
- Integration role: this is a pluggable policy for IRBuilder, sitting between “always materialize instructions” and more aggressive target-aware simplification.
- Risks/study notes: folding policy is intentionally minimal and nonuniform; some ops use `ConstantExpr` constructors directly while others use explicit fold helpers, so behavior can differ across opclasses.
