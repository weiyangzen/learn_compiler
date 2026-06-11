# Research: sources/llvm-project/clang/include/clang/Analysis/Analyses/ThreadSafety.h

Source group: `group-004778-9df78a290a8f`
Grouped report: `Docs/researches/groups/group-004778-9df78a290a8f_research.md`

## `sources/llvm-project/clang/include/clang/Analysis/Analyses/ThreadSafety.h`
- Purpose: public interface for Clang’s intra-procedural thread-safety analysis and its diagnostics.
- Important symbols: enums model protected operations, lock kinds, access kinds, and inconsistency categories; `ThreadSafetyHandler` is the extensible diagnostic sink; `runThreadSafetyAnalysis(...)` executes the checker; `threadSafetyCleanup(...)` releases cached `BeforeSet` state; `getLockKindFromAccessKind` maps read/write intent to required lock strength.
- Dependencies/integration: analysis is driven from an `AnalysisDeclContext`; diagnostics reference AST declarations and `SourceLocation`s.
- Risks/study notes: handler surface is large and policy-heavy; callers must manage the `BeforeSet **` cache lifecycle correctly if they reuse analysis state.
