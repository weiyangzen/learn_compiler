# Research: sources/llvm-project/clang/test/AST/ast-dump-recovery.cpp

Source group: `group-005028-71404d51c3e4`
Grouped report: `Docs/researches/groups/group-005028-71404d51c3e4_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-recovery.cpp`
- Purpose: C++ recovery-AST stress test, including enabled/disabled recovery modes, overload resolution failures, bad member access, invalid initialization, ctor initializers, return deduction failures, and statement recovery.
- Important symbols/config: dual `RUN` lines compare `-frecovery-ast -frecovery-ast-type` against `-fno-recovery-ast` using `CHECK` and `DISABLED`; symbols include `invalid_call`, `ambig_call`, `Foo/Foo2`, `InvalidInitalizer`, `ValueCategory`, `CtorInitializer`, `brokenDeducedReturn`, `GH112560`, `test_stmt_recovery`.
- Dependencies: C++17 parsing with exceptions enabled, overload resolution, dependent/recovery typing, AST dumper support for value categories (`lvalue`, `xvalue`), constructor init nodes, and default-member-initializer recovery.
- Integration role: validates that Clang preserves enough AST shape to dump erroneous C++ constructs and that disabling recovery suppresses these `RecoveryExpr` nodes.
- Risks: very broad and brittle; minor semantic changes can alter recovered types/categories. There is also a visible `CHECK-NEDT` typo in the `a3` initializer block that looks like a maintenance hazard.
- Study notes: `Foo2` is useful for contrasting recovery from bad member calls with partially known return types; `brokenDeducedReturn` documents an intentional limitation where later valid returns are still wrapped after deduction already failed.
