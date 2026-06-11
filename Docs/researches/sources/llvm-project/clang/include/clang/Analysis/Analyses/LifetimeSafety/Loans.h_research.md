# Research: sources/llvm-project/clang/include/clang/Analysis/Analyses/LifetimeSafety/Loans.h

Source group: `group-004777-cfc9cd97ed61`
Grouped report: `Docs/researches/groups/group-004777-cfc9cd97ed61_research.md`

## `sources/llvm-project/clang/include/clang/Analysis/Analyses/LifetimeSafety/Loans.h`
- Purpose: defines borrowed-storage representation (`AccessPath`, `Loan`) and storage/ID management (`LoanManager`).
- Important symbols:
  - `LoanID` typed wrapper.
  - `AccessPath` kinds: `ValueDecl`, `MaterializeTemporary`, `PlaceholderParam`, `PlaceholderThis`, `NewAllocation`.
  - `Loan` storing ID, access path, and issuing expression (nullable for placeholders).
  - `LoanManager::createLoan`, `getLoan`, `getLoans`.
- Dependencies: AST decl/expr nodes, `Utils`, LLVM raw streams.
- Integration role: canonical storage identity for the lifetime analysis; `IssueFact` and `ExpireFact` refer to loans/access paths rather than raw AST alone.
- Risks / subtle points:
  - Access-path modeling is intentionally incomplete: comment explicitly notes missing field/subscript/general heap/global modeling.
  - Placeholder paths never expire within the function, which is a strong interprocedural assumption about caller-owned storage.
- Study notes: important to separate “origin” from “loan”: origins are carriers on pointer-like values; loans are the underlying borrowed storage identities.
