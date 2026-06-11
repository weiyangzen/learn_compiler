# Research: sources/llvm-project/clang/include/clang/Analysis/Analyses/CFGReachabilityAnalysis.h

Source group: `group-004777-cfc9cd97ed61`
Grouped report: `Docs/researches/groups/group-004777-cfc9cd97ed61_research.md`

## `sources/llvm-project/clang/include/clang/Analysis/Analyses/CFGReachabilityAnalysis.h`
- Purpose: lazy reverse reachability analysis for Clang CFG blocks.
- Important symbols:
  - `CFGReverseBlockReachabilityAnalysis`.
  - Internal caches: `ReachableSet` (`BitVector`), `ReachableMap` keyed by destination block ID, plus `analyzed` bitmap.
  - API: constructor from `CFG`, `isReachable(Src, Dst)`, private `mapReachability(Dst)`.
- Dependencies: LLVM `BitVector`, `DenseMap`; forward declarations of `CFG` and `CFGBlock`.
- Integration role: reusable query engine for analyses/checkers that repeatedly ask whether many sources can reach a common destination.
- Risks / subtle points:
  - The design is destination-centric; performance is good for repeated same-destination queries but not obviously for uniformly random pairs.
  - Block IDs are used as stable indices; correctness assumes CFG block numbering is dense and stable over analysis lifetime.
- Study notes: this is intentionally “mostly path-insensitive”; callers should not mistake reachability for condition-sensitive executability.
