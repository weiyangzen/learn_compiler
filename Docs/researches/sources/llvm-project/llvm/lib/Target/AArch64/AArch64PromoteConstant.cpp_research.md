# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64PromoteConstant.cpp

Source group: `group-006407-b136207115c3`
Grouped report: `Docs/researches/groups/group-006407-b136207115c3_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64PromoteConstant.cpp`
- Purpose: Module pass that promotes selected constants, mainly aggregate constants involving vectors, into internal globals and replaces repeated in-function constant materialization with loads.
- Important symbols: `AArch64PromoteConstant`, `PromotedConstant`, `PromotionCacheTy`, `UpdateRecord`, `isConstantUsingVectorTy`, `containsOnlyConstantData`, `shouldConvertUse`, `shouldConvertImpl`, `computeInsertionPoint`, `insertDefinitions`, `promoteConstants`. Hidden stress flag: `aarch64-stress-promote-const`.
- Dependencies: Uses IR-level analyses and APIs: `DominatorTree`, `IRBuilder`, `GlobalVariable`, `Instruction`, `IntrinsicInst`, and module/function iteration.
- Integration role: Canonicalizes repeated constant formation into shared global loads when legal and likely profitable, with insertion points chosen to minimize load count while preserving dominance.
- Risks: Intentionally conservative. It refuses constants containing `GlobalValue`, `BlockAddress`, `ConstantExpr`, scalable vectors, inline asm uses, many operand positions requiring immediate constants, and most plain vector constants unless stress mode is on. Profitability is heuristic, not target-cost driven.
- Study notes: The dominance-based insertion-point merging is the core algorithmic part. The pass is module-wide but caches promotion decisions/globals per constant across functions.
