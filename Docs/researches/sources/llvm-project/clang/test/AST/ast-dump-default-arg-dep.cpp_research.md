# Research: sources/llvm-project/clang/test/AST/ast-dump-default-arg-dep.cpp

Source group: `group-005015-364933900c8e`
Grouped report: `Docs/researches/groups/group-005015-364933900c8e_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-default-arg-dep.cpp`
- Purpose: regression test for error-recovery AST dependence propagation through `CXXDefaultArgExpr`.
- Configuration: negative parse with recovery enabled: `not %clang_cc1 ... -ast-dump -frecovery-ast`.
- Important symbols: `void fun(int arg = foo());` intentionally references an undeclared `foo`, and `test()` calls `fun()` so the default argument is instantiated in the dump.
- Dependencies/integration: relies on `RecoveryExpr` generation during semantic recovery and on `CXXDefaultArgExpr` inheriting dependent/error state from its inner expression.
- Risks: output is intentionally tied to recovery diagnostics internals; any change in dependent-type spelling or error propagation policy will break the check.
- Study notes: the single check is narrow but important: the outer default-argument node must remain marked `'<dependent type>' contains-errors lvalue`, not just the inner recovery node.
