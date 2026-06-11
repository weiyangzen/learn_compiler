# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/PointerArithChecker.cpp

Source group: `group-004995-03164a6d1085`
Grouped report: `Docs/researches/groups/group-004995-03164a6d1085_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/PointerArithChecker.cpp`
- Purpose: path-sensitive checker for dangerous pointer arithmetic on non-array objects and on base-class pointers into arrays of derived objects.
- Important state: `RegionState` maps `MemRegion*` to `AllocKind` (`SingleObject`, `Array`, `Unknown`, `Reinterpreted`).
- Key symbols: `getArrayRegion()`, `getPointedRegion()`, `reportPointerArithMisuse()`, `checkPostStmt(CXXNewExpr/CallExpr/CastExpr)`, `checkPreStmt(BinaryOperator/UnaryOperator/ArraySubscriptExpr/CastExpr)`.
- Integration role: infers allocation kind from `new`, common C allocators, array-to-pointer decay, and bitcasts; pre-statement hooks diagnose arithmetic patterns.
- Risks: intentionally suppresses warnings for symbolic regions of unknown origin to avoid false positives; reinterpret casts and placement-new array cases mark regions as `Reinterpreted`, disabling many reports.
- Study notes: the polymorphic-array warning is separate from the generic non-array warning and depends on `CXXBaseObjectRegion` traversal.
