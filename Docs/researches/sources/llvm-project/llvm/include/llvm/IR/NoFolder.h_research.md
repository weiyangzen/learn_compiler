# Research: sources/llvm-project/llvm/include/llvm/IR/NoFolder.h

Source group: `group-006216-c3638583c681`
Grouped report: `Docs/researches/groups/group-006216-c3638583c681_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/NoFolder.h`
Purpose: `IRBuilderFolder` implementation that disables constant folding, mainly for pedagogy or passes that want explicit instructions rather than folded constants.

- Important symbols: `NoFolder final : IRBuilderFolder`; almost every `Fold*` override returns `nullptr`, signaling “do not simplify”.
- Only `CreatePointerCast` and `CreatePointerBitCastOrAddrSpaceCast` are implemented, and they always create cast instructions from constants because “unfolded constants” cannot exist as constant objects.
- Dependencies: `IRBuilderFolder` contract, IR instruction classes, `FastMathFlags`, GEP/cast APIs.
- Integration role: plug into `IRBuilder` so builder-created IR preserves explicit operations instead of hiding them behind `ConstantExpr`/constant folding.
- Risks: callers expecting fold-time canonicalization or constants may get extra instructions; this changes optimization exposure and can affect downstream passes or tests that compare IR textually.
- Study notes: the key design constraint is stated in the header comment: disabling folding does not mean creating “non-folded constants”; it means emitting instructions wherever possible.
