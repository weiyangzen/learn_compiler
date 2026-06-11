# Research: sources/llvm-project/llvm/lib/Analysis/IVUsers.cpp

Source group: `group-006254-d320d4cfa0f0`
Grouped report: `Docs/researches/groups/group-006254-d320d4cfa0f0_research.md`

## `sources/llvm-project/llvm/lib/Analysis/IVUsers.cpp`
- Purpose: builds `IVUsers`, a loop analysis that finds “interesting” induction-variable-derived expressions and records unreduced users for later transforms such as LSR.
- Key entry points: `IVUsersAnalysis::run`, legacy `IVUsersWrapperPass`, `IVUsers::IVUsers`, `IVUsers::AddUsersIfInteresting`, `IVUsers::getExpr`, `IVUsers::getStride`, and `IVStrideUse::deleted`.
- Core logic: `isInteresting` only treats certain `SCEVAddRecExpr`/`SCEVAddExpr` shapes as worth tracking; `AddUsersIfInteresting` recursively walks use-def chains, rejects unsafe/speculative or illegal-width expressions, skips ephemeral values, and records terminal users through `AddUser`.
- Post-inc handling: `IVUseShouldUsePostIncValue` decides pre-inc vs post-inc by loop containment, latch dominance, and PHI incoming blocks. `normalizeForPostIncUseIf` is guarded by an invertibility check via `denormalizeForPostIncUse`; non-invertible normalization discards the use.
- Dependencies: `ScalarEvolution`, `LoopInfo`, `DominatorTree`, `AssumptionCache`, `CodeMetrics`, `DataLayout`, and SCEV normalization helpers. This is analysis infrastructure for loop-strength-reduction style consumers.
- Risks/study notes: behavior is intentionally conservative around non-affine addrecs, unsafe speculation, >64-bit integers, illegal integer types, and values outside the loop. Read `AddUsersIfInteresting` first; it is the control center for recursion, filtering, and post-inc normalization.
