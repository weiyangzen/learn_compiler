# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Core/CheckerHelpers.cpp

Source group: `group-005001-55d3295de755`
Grouped report: `Docs/researches/groups/group-005001-55d3295de755_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Core/CheckerHelpers.cpp`
- Purpose: provides small recursive AST predicates and utility conversions used by checkers.
- Important symbols:
  - Structural queries: `containsMacro`, `containsEnum`, `containsStaticLocal`, `containsBuiltinOffsetOf`.
  - `parseAssignment`: extracts `(VarDecl, RHS Expr)` from either assignment statements or single-decl initializers.
  - `getNullabilityAnnotation`: reads `AttributedType` nullability into analyzer enum.
  - `tryExpandAsInteger`: expands a macro definition to an integer literal, stripping parens and optional leading minus.
  - `operationKindFromOverloadedOperator`: maps `OverloadedOperatorKind` to unary/binary operator enums using generated operator tables.
  - `getPointeeVal`, `isWithinStdNamespace`.
- Dependencies: AST decl/expr nodes, `Preprocessor`, `ProgramState`, generated operator definition headers.
- Integration role: shared building blocks for checker implementations, avoiding repeated AST-recursion boilerplate.
- Risks:
  - recursive traversals are simple and potentially expensive on large expressions.
  - `parseAssignment` assumes `DeclStmt` is single-decl and asserts accordingly.
  - macro integer expansion only handles definitions ending in a literal token; complex macro expressions are intentionally unsupported.
- Study notes: `operationKindFromOverloadedOperator` is table-driven and worth remembering when studying operator-related checkers.
