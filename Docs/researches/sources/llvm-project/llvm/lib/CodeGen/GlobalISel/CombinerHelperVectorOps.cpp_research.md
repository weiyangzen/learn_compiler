# Research: sources/llvm-project/llvm/lib/CodeGen/GlobalISel/CombinerHelperVectorOps.cpp

Source group: `group-006279-618b9a68a397`
Grouped report: `Docs/researches/groups/group-006279-618b9a68a397_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/GlobalISel/CombinerHelperVectorOps.cpp`
- Purpose: combines vector element extracts/inserts and `G_VSCALE` arithmetic into simpler or more target-friendly forms.
- Important symbols: extract-related matchers (`matchExtractVectorElement`, `...WithDifferentIndices`, `...WithBuildVector`, `...WithBuildVectorTrunc`, `...WithShuffleVector`), `matchInsertVectorElementOOB`, and `matchAddOfVScale` / `matchMulOfVScale` / `matchSubOfVScale` / `matchShlOfVScale`.
- Dependencies/configuration: depends on constant-index discovery helpers (`getIConstantVRegValWithLookThrough`), vector typed wrappers (`GExtractVectorElement`, `GBuildVector`, `GShuffleVector`, `GInsertVectorElement`, `GVScale`), `TargetLowering::aggressivelyPreferBuildVectorSources`, and legality checks for replacement ops/constants.
- Integration role: peels through vector constructors/shuffles when the index is known, folds fixed-vector out-of-bounds accesses to `undef`, and algebraically combines `vscale` expressions into a single `G_VSCALE`.
- Risks/study notes: most profitable folds require single-use producers to avoid worsening code size; out-of-bounds handling is only for fixed vectors; shuffle extraction assumes mask index is valid after constant index lookup and uses negative mask entries to produce `undef`; `matchInsertVectorElementOOB` currently turns OOB insert on fixed vectors into full-vector `undef`, which is aggressive and worth checking against GlobalISel semantics expectations.
