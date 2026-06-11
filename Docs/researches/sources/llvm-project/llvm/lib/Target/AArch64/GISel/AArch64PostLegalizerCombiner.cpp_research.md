# Research: sources/llvm-project/llvm/lib/Target/AArch64/GISel/AArch64PostLegalizerCombiner.cpp

Source group: `group-006424-2334740c3d86`
Grouped report: `Docs/researches/groups/group-006424-2334740c3d86_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/GISel/AArch64PostLegalizerCombiner.cpp`

Purpose: post-legalization generic-MIR combiner. Unlike pre-legalizer combines, these must preserve legality; unlike lowering, they target optimization/canonicalization rather than pseudo formation.

Important symbols/configuration:
- `AArch64PostLegalizerCombinerImpl : public Combiner` with generated rules from `AArch64GenPostLegalizeGICombiner.inc`.
- Hand-written match/apply helpers cover several profitable AArch64-specific transforms:
  - pairwise-add extraction from `G_EXTRACT_VECTOR_ELT` of `G_FADD`
  - constant multiply into shift/add/sub sequences
  - `G_MERGE_VALUES` -> `G_ZEXT`
  - `G_ANYEXT` -> `G_ZEXT` for compare results
  - split 128-bit zero vector stores into two 64-bit stores
  - boolean select-mask folding to `AArch64::G_BSP`
  - compare-mask idiom to signed-less-than vector compare
  - extended multiply to `G_{U,S}MULL`
  - reassociation around `sub/add/mul`
- `AArch64PostLegalizerCombiner` pass also runs `optimizeConsecutiveMemOpAddressing`, a non-generated pass-level transform for store sequences.

Dependencies:
- `GISelValueTracking`, `GISelCSEInfo`, `MachineDominatorTree`, `LegalizerInfo`.
- `MIPatternMatch` and AArch64 pseudos.
- New and legacy pass-manager plumbing.

Integration role:
- Runs after legalization and before lowering/selection, where types are stable enough for AArch64-specific canonical forms to be profitable.
- `optimizeConsecutiveMemOpAddressing` specifically compensates for earlier `G_PTR_ADD` reassociation that can block later `STP` formation.

Risks:
- Some transforms depend on subtle profitability heuristics or selector expectations; wrong thresholds can trade one backend optimization off against another.
- The consecutive-store pass is sensitive to aliasing/order assumptions, load interleaving, and exact size/alignment/offset constraints.
- The pass sets `MaxIterations=1` and `ObserverLevel::SinglePass`; transforms must work well without iterative cleanup.

Study notes:
- The hand-written matcher/apply helpers are high-value reading because they encode AArch64-specific combines not expressible or convenient in tablegen.
- The consecutive-store optimization explains an important backend pattern: sometimes later passes intentionally undo earlier canonicalization to unlock addressing modes.
