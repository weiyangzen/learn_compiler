# Research: sources/llvm-project/clang/test/AST/ast-dump-defer-ts.c

Source group: `group-005015-364933900c8e`
Grouped report: `Docs/researches/groups/group-005015-364933900c8e_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-defer-ts.c`
- Purpose: regression test for AST dumping of the C23 `_Defer` extension guarded by `-fdefer-ts`.
- Configuration: both direct AST dump and serialized PCH-backed dump are active; language mode is `-std=c23`, target `x86_64-linux-gnu`.
- Important symbols: function `f` contains `_Defer 3;`, `_Defer { 4; }`, and nested `_Defer _Defer if (true) {}`. Checks expect `DeferStmt` nodes wrapping an `IntegerLiteral`, a `CompoundStmt`, and another `DeferStmt`/`IfStmt` chain.
- Dependencies/integration: depends on Clang parser/AST support for `_Defer` and on dump support for the new `DeferStmt` node. The `if (true)` body shows that C dumping here can still emit `CXXBoolLiteralExpr`, which is part of the visible expected output.
- Risks: extension syntax and dump spelling may still be unstable; nested `_Defer` formatting is especially easy to regress.
- Study notes: compact test, but useful as the visible contract for how `_Defer` is represented structurally and how it survives serialization.
