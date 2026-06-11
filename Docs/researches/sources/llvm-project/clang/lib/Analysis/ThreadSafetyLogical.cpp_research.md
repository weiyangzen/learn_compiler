# Research: sources/llvm-project/clang/lib/Analysis/ThreadSafetyLogical.cpp

Source group: `group-004849-7157018aa67b`
Grouped report: `Docs/researches/groups/group-004849-7157018aa67b_research.md`

## `sources/llvm-project/clang/lib/Analysis/ThreadSafetyLogical.cpp`
Purpose: implements implication checking over logical expressions (`LExpr`) used in fact-checking capability expressions.

Important symbols/configuration:
- Internal `implies(const LExpr *LHS, bool LNeg, const LExpr *RHS, bool RNeg)` recursively evaluates implication while carrying negation state instead of normalizing the tree up front.
- Handles `And`, `Or`, and `Not` via De Morgan-style recursion; `Terminal` nodes end recursion.
- Public entrypoint: `clang::threadSafety::lexpr::implies(const LExpr *LHS, const LExpr *RHS)` initializes with both sides unnegated.

Dependencies:
- Depends on `ThreadSafetyLogical.h`’s logical expression hierarchy and LLVM RTTI helpers (`cast`).

Integration role:
- Provides the logical entailment primitive used when thread-safety facts are expressed as boolean compositions of capability predicates.

Risks:
- Terminal equality uses pointer equality on `SExpr` leaves, with an explicit FIXME saying semantic equality should be used instead. That can miss logically identical but separately allocated terms.
- The implementation is purely structural and recursive; complex expressions may be sensitive to canonicalization quality done elsewhere.

Study notes:
- The key idea is asymmetric recursion: recurse RHS until terminal, then recurse LHS, then compare terminals.
- The negation flags are the important simplification device; this code avoids explicit rewriting of the expression tree.
