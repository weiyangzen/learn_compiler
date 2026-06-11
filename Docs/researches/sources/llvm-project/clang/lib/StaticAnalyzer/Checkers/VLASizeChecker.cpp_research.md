# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/VLASizeChecker.cpp

Source group: `group-004999-0fa1b85140d2`
Grouped report: `Docs/researches/groups/group-004999-0fa1b85140d2_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/VLASizeChecker.cpp`
- Purpose: path-sensitive checker for dangerous VLA declarations and `sizeof(VLA)` uses. It validates each VLA dimension, diagnoses undefined/zero/negative/overflowing sizes, and sets dynamic extent for VLA-backed regions.
- Important symbols: `VLASizeChecker`, `checkVLA`, `checkVLAIndexSize`, `reportBug`, `reportTaintBug`, `VLASize_Kind`. Two `BugType`s separate generic VLA issues from tainted-data diagnostics.
- Dependencies: `CheckerContext`, `ProgramStateRef`, `SValBuilder`, `DynamicExtent`, taint APIs (`isTainted`, `getTaintedSymbols`), and AST `VariableArrayType`.
- Integration role: runs on `PreStmt<DeclStmt>` and `PreStmt<UnaryExprOrTypeTraitExpr>`. For declarations it computes total byte extent and stores it with `setDynamicExtent`; for `sizeof(type)` it only validates the VLA dimensions and updates state assumptions.
- Risks: `checkVLAIndexSize` returns `nullptr` for `SizeV.isUnknown()`, so analysis stops exploring rather than preserving state; overflow detection only works when dimensions are concretely known; a known zero index causes early termination due to an `assume`/`getKnownValue` mismatch workaround.
- Study notes: the VLA walk intentionally collects all dimensions until the innermost variably modified type; byte-size multiplication is done in `size_t` space, not source integer type space.
