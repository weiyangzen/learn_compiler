# Research: sources/llvm-project/llvm/lib/CodeGen/GlobalISel/CombinerHelperCasts.cpp

Source group: `group-006279-618b9a68a397`
Grouped report: `Docs/researches/groups/group-006279-618b9a68a397_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/GlobalISel/CombinerHelperCasts.cpp`
- Purpose: canonicalizes and simplifies cast chains around `G_SEXT`, `G_ZEXT`, `G_TRUNC`, `G_ANYEXT`, `G_SEXT_INREG`, and some casted aggregates.
- Important symbols: `matchSextOfTrunc`, `matchZextOfTrunc`, `matchNonNegZext`, `matchTruncateOfExt`, `isCastFree`, `matchCastOfSelect`, `matchExtOfExt`, `matchCastOfBuildVector`, `matchNarrowBinop`, `matchCastOfInteger`, `matchRedundantSextInReg`.
- Dependencies/configuration: heavy use of GlobalISel typed wrappers (`GSext`, `GTrunc`, `GExtOp`, `GSelect`, `GBuildVector`, `GBinOp`), `TargetLowering` cost hooks (`isSExtCheaperThanZExt`, free-cast queries), legality checks, and instruction flags (`NoSWrap`, `NoUWrap`, `NonNeg`).
- Integration role: provides combine predicates/builders that collapse redundant cast ladders, sink free casts through `select`/`build_vector`, narrow binops after truncation, and preserve semantic flags when possible.
- Risks/study notes: several transforms require single-use producers to avoid duplicating work; flag propagation is selective and easy to miss (`NonNeg` preserved only on specific `zext` paths); `matchSextOfTrunc` has a width floor of 8 bits, intentionally avoiding `i1`-like cases; `matchRedundantSextInReg` mutates uses through `Observer`, so this file is tightly coupled to change-tracking correctness.
