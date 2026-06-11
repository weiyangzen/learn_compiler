# Research: sources/llvm-project/clang/include/clang/Analysis/Analyses/LifetimeSafety/LifetimeStats.h

Source group: `group-004777-cfc9cd97ed61`
Grouped report: `Docs/researches/groups/group-004777-cfc9cd97ed61_research.md`

## `sources/llvm-project/clang/include/clang/Analysis/Analyses/LifetimeSafety/LifetimeStats.h`
- Purpose: accumulates and prints statistics for missing-origin coverage in lifetime analysis.
- Important symbols:
  - `LifetimeSafetyStats` with `ExprStmtClassToMissingOriginCount` and `ExprTypeToMissingOriginCount`.
  - `printStats(const LifetimeSafetyStats&)`.
- Dependencies: `TypeBase.h`, LLVM `DenseMap` and `StringMap`.
- Integration role: optional observability side-channel for analysis quality/coverage, not part of the core checking algorithm.
- Risks / subtle points:
  - Stats are keyed by raw `Type*` and statement-class names, so interpretation depends on stable AST type identities and frontend printing logic elsewhere.
- Study notes: small file, but it signals the project is tracking “where origins are missing,” which is useful when analyzing false negatives.
