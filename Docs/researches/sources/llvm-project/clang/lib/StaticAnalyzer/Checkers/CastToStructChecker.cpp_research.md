# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/CastToStructChecker.cpp

Source group: `group-004990-3274520ac26e`
Grouped report: `Docs/researches/groups/group-004990-3274520ac26e_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/CastToStructChecker.cpp`
- Purpose: AST-only checker for suspicious pointer casts to struct/class pointers, especially casting non-record pointers to record pointers and widening casts to larger record layouts.
- Important symbols/config: `CastToStructVisitor` derives from `DynamicRecursiveASTVisitor` and implements all logic in `VisitCastExpr`. `CastToStructChecker` runs it via `check::ASTCodeBody`.
- Dependencies: canonical type inspection (`PointerType`, record/incomplete/reference checks), unary/address-of patterns, and `BugReporter::EmitBasicReport`.
- Integration role: flow-insensitive CWE-588 style checker that flags likely layout-mismatch bugs without requiring path analysis.
- Risks: deliberately permissive for `void *`, incomplete types, non-address-of expressions, and reference-backed values. Widening detection compares static bit widths only; it does not reason about provenance, aliasing guarantees, or custom serialization layouts.
- Study notes: there are effectively two diagnostics: “cast from non-struct type to struct type” and “widening cast to struct type”. Both are source-pattern warnings, not proof of invalid access.
