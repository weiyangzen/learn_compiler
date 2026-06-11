# Research: sources/llvm-project/llvm/include/llvm/XRay/BlockVerifier.h

Source group: `group-006248-10661c8c3b9e`
Grouped report: `Docs/researches/groups/group-006248-10661c8c3b9e_research.md`

## `sources/llvm-project/llvm/include/llvm/XRay/BlockVerifier.h`
- Purpose: `RecordVisitor` that validates FDR block record sequences against expected format transitions.
- Important symbols: `BlockVerifier`, `State` enum, `CurrentRecord`, `transition`, `verify`, `reset`.
- Dependencies/config: uses FDR record model and LLVM `Error`.
- Integration role: validation layer before expansion/printing/indexing.
- Risks: correctness is entirely driven by the transition table implemented elsewhere; callers need to invoke `verify()` after visiting records, not just rely on per-visit errors.
- Study notes: `State` values are deliberately index-sized, suggesting transition tables/arrays in the implementation.
