# Research: sources/llvm-project/clang/test/AST/ast-dump-default-init.cpp

Source group: `group-005015-364933900c8e`
Grouped report: `Docs/researches/groups/group-005015-364933900c8e_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-default-init.cpp`
- Purpose: validates AST dumping of default member initialization that binds a temporary to a reference member, in both text and JSON formats.
- Configuration: one textual dump run and one JSON dump run. The JSON path uses `-fsyntax-only -ast-dump=json`.
- Important symbols: `struct B { const A &a = A{{0}}; };` plus `B b{};` in `test()` triggers `CXXDefaultInitExpr` with `has rewritten init`. The expected rewritten tree is `ExprWithCleanups -> MaterializeTemporaryExpr -> ImplicitCastExpr -> CXXFunctionalCastExpr -> InitListExpr`.
- Dependencies/integration: exercises AST lifetime-extension metadata, especially `MaterializeTemporaryExpr` fields like `extendingDecl`, `storageDuration`, and `boundToLValueRef`. The JSON checks validate schema fields and nesting, not just human-readable text.
- Risks: highly sensitive to AST JSON schema evolution and to changes in how rewritten initializers or temporary materialization are represented.
- Study notes: this is a good reference for how Clang records reference lifetime extension in dumps, and for the JSON field names used by downstream tooling that parses AST dumps.
