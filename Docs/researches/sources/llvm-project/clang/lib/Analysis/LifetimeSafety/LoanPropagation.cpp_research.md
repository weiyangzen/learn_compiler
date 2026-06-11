# Research: sources/llvm-project/clang/lib/Analysis/LifetimeSafety/LoanPropagation.cpp

Source group: `group-004847-b17de20714d4`
Grouped report: `Docs/researches/groups/group-004847-b17de20714d4_research.md`

## `sources/llvm-project/clang/lib/Analysis/LifetimeSafety/LoanPropagation.cpp`
- Purpose: forward dataflow mapping origins to the sets of loans they currently hold.
- Important symbols: prepass `computePersistentOrigins` splits origins into cross-block vs block-local; local `Lattice` stores `PersistentOrigins` and `BlockLocalOrigins`; transfers handle `IssueFact`, `OriginFlowFact`, `KillOriginFact`, and `ExpireFact`; `buildOriginFlowChain` reconstructs a same-block provenance chain for a loan.
- Dependencies/integration/risk/study notes: depends on `FactManager`, `LoanSet`/`OriginLoanMap` factories, and `Utils` joins; optimization strategy is explicit: only persistent origins participate in block joins, improving cost but making state layout nontrivial; provenance reconstruction currently stops at block boundaries, a documented limitation with diagnostic impact.
