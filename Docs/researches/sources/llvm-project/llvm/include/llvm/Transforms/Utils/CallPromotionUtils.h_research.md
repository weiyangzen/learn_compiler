# Research: sources/llvm-project/llvm/include/llvm/Transforms/Utils/CallPromotionUtils.h

Source group: `group-006246-7bfbddad1351`
Grouped report: `Docs/researches/groups/group-006246-7bfbddad1351_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/CallPromotionUtils.h`
- Purpose: utilities for promoting indirect calls to direct or guarded direct calls, including devirtualization patterns.
- Important symbols: legality check `isLegalToPromote`, direct rewrite `promoteCall`, guarded rewrites `promoteCallWithIfThenElse`, vtable-based promotion `promoteCallWithVTableCmp`, heuristic helper `tryPromoteCall`, and generic predicated clone `versionCallSite`.
- Dependencies/integration: uses `CallBase`, `Function`, `CastInst`, `MDNode`, contextual profiling (`PGOContextualProfile`), and vtable address-point constants.
- Risks/study notes: type matching allows only exact or bitcast-compatible signatures; guarded promotion explicitly clones CFG around the callsite, so downstream passes must handle new branches/blocks and profile metadata.
