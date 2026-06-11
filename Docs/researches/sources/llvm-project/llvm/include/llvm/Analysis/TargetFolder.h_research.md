# Research: sources/llvm-project/llvm/include/llvm/Analysis/TargetFolder.h

Source group: `group-006162-c716e6ce1ac7`
Grouped report: `Docs/researches/groups/group-006162-c716e6ce1ac7_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/TargetFolder.h`
Purpose: target-aware constant folder used by `IRBuilder`. Important symbols: `TargetFolder` implementing `IRBuilderFolder`, holding `const DataLayout &DL`, and overriding fold hooks for binary ops, compares, casts, GEPs, selects, aggregates, vector ops, and binary intrinsics; most paths fold only when operands are constants and use `ConstantFold*` helpers or `ConstantExpr` plus `ConstantFoldConstant`. Dependencies span `ConstantFolding.h`, `ConstantFold.h`, `Constants.h`, `IRBuilderFolder.h`, and operator flag types, making this the bridge between IRBuilder and target/data-layout-sensitive folding. Risks/study notes: many methods deliberately return `nullptr` for nonconstant inputs, `FastMathFlags` are mostly ignored except by signature, and desirability checks for `ConstantExpr` affect whether expressions are materialized or directly folded.
