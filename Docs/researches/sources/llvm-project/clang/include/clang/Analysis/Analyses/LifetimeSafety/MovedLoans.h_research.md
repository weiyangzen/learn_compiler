# Research: sources/llvm-project/clang/include/clang/Analysis/Analyses/LifetimeSafety/MovedLoans.h

Source group: `group-004777-cfc9cd97ed61`
Grouped report: `Docs/researches/groups/group-004777-cfc9cd97ed61_research.md`

## `sources/llvm-project/clang/include/clang/Analysis/Analyses/LifetimeSafety/MovedLoans.h`
- Purpose: forward analysis tracking loans whose underlying storage has been moved.
- Important symbols:
  - `MovedLoansMap = ImmutableMap<LoanID, const Expr *>`.
  - `MovedLoansAnalysis` constructor and `getMovedLoans(ProgramPoint)`.
- Dependencies: `Facts`, `LiveOrigins`, `LoanPropagation`, CFG, `AnalysisDeclContext`.
- Integration role: enriches lifetime diagnostics by distinguishing moved-from storage from ordinary expiration/invalidation cases.
- Risks / subtle points:
  - Depends on both live-origins and loan-propagation results, so its correctness relies on consistent fact semantics across analyses.
- Study notes: the header shows moved-state is tracked per-loan with the responsible expression retained for diagnostics.
