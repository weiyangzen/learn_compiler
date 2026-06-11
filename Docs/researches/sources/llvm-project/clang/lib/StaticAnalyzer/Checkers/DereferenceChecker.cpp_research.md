# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/DereferenceChecker.cpp

Source group: `group-004991-f297eea81c58`
Grouped report: `Docs/researches/groups/group-004991-f297eea81c58_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/DereferenceChecker.cpp`
- Purpose: builtin null/undefined/fixed-address dereference checker plus a sibling null-pointer-arithmetic checker.
- Important symbols: `DerefBugType` customizes array/field phrasing; `DereferenceChecker` is a `CheckerFamily` over `check::Location`, `check::Bind`, `check::PreStmt<BinaryOperator>`, and `ImplicitNullDerefEvent` dispatch; frontends are `NullDerefChecker`, `FixedDerefChecker`, `NullPointerArithmChecker`.
- Dependencies: core symbolic execution (`assume`, `generateSink/ErrorNode`), bugreporter utilities (`trackExpressionValue`, `getDerefExpr`), target info for x86 address-space suppression, and `CheckerHelpers::parseAssignment`.
- Integration role: `checkLocation()` diagnoses direct loads/stores through null/undef/fixed addresses; `checkBind()` handles reference binding and label addresses; `checkPreStmt()` warns on arithmetic like `NULL + x` or `p - NULL`; implicit-null cases are surfaced as events for other checkers.
- Risks: suppression rules are architecture/address-space aware and can hide reports; constant-address deref is treated specially and may be valid in niche code if that checker is disabled; reference initialization intentionally does not constrain nullness afterward to match runtime behavior, which is subtle but important.
- Study notes: report text is specialized for array subscripts, member access, ivar access, and unary deref; `AddDerefSource()` enriches diagnostics with variable/field provenance.
