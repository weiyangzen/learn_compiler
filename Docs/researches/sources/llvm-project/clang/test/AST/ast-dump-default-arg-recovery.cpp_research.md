# Research: sources/llvm-project/clang/test/AST/ast-dump-default-arg-recovery.cpp

Source group: `group-005015-364933900c8e`
Grouped report: `Docs/researches/groups/group-005015-364933900c8e_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-default-arg-recovery.cpp`
- Purpose: verifies AST dump fidelity for an invalid default argument whose expression has the wrong type, and ensures Clang preserves the erroneous subexpression tree.
- Configuration: same recovery path as above: `not %clang_cc1 ... -ast-dump -frecovery-ast`.
- Important symbols: `foo` is declared `void foo();`, then used in `void fun(int arg = foo());`, forcing an invalid `int` default initializer. The expected AST is an `invalid` `ParmVarDecl` with `cinit`, containing a `RecoveryExpr` of type `int`, and still exposing the nested `DeclRefExpr` to `foo`.
- Dependencies/integration: depends on semantic recovery wrapping the invalid conversion instead of collapsing it into an opaque failure.
- Risks: brittle to recovery-expression shape and type attribution; if recovery starts modeling the failed conversion differently, the structural check will need updating.
- Study notes: unlike the previous file, this test focuses on preserving inner expression structure, not just the propagated `contains-errors` flag.
