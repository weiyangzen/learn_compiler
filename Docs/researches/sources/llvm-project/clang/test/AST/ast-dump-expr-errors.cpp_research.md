# Research: sources/llvm-project/clang/test/AST/ast-dump-expr-errors.cpp

Source group: `group-005015-364933900c8e`
Grouped report: `Docs/researches/groups/group-005015-364933900c8e_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-expr-errors.cpp`
- Purpose: verifies `contains-errors` propagation through expression ASTs under recovery, from simple unresolved references up to compound expressions and type-recovering casts.
- Configuration: negative recovery dump with GNU++17, exceptions enabled, and unused-value warnings suppressed.
- Important symbols: `a = bar();` yields a `RecoveryExpr`; `b = bar(baz(), qux());` checks propagation through `CallExpr`; `c = &(bar() + baz()) * 10;` checks propagation through `BinaryOperator`, `UnaryOperator`, and `ParenExpr`; `d = static_cast<int>(bar() + 1);` ensures the error flag persists even after the outer type becomes concrete; `decltype(bar()) f;` must produce an `invalid` declaration.
- Dependencies/integration: depends on Clang recovery ASTs preserving unresolved lookups and marking enclosing nodes with `contains-errors`.
- Risks: tied to recovery-expression modeling and type-printing (`'<dependent type>'` in particular). Any change in whether Clang wraps certain failures in `RecoveryExpr` versus other error nodes will affect multiple checks.
- Study notes: this file is a focused reference for recovery flag propagation rules: error state is expected to taint enclosing expressions structurally, not just leaf nodes.
