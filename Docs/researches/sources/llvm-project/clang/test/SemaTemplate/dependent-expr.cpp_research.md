# Research: sources/llvm-project/clang/test/SemaTemplate/dependent-expr.cpp

Source group: `group-006093-2d5ca3b57d7e`
Grouped report: `Docs/researches/groups/group-006093-2d5ca3b57d7e_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/dependent-expr.cpp`
Purpose: assorted dependent-expression regressions covering casts, statement expressions, local classes, constexpr members, destructors, and binding-count tricks.

- Configuration: `%clang_cc1 -fsyntax-only -verify -std=c++2a`.
- Important symbols: namespaces `PR6045`, `PR7198`, `PR10837`, `PR45083`, `BindingInStmtExpr`, `PR65153`, plus helper template `CastDependentIntToPointer`.
- Dependencies: expression instantiation, GNU statement expressions, dependent decltype, local binding decomposition, NTTP references.
- Integration role: catches Sema crashes / wrong typing in obscure dependent expression forms.
- Risks: mixes GNU extensions with template dependence; some failures are intentionally type alias mismatches after instantiation.
- Study notes: `PR45083` and `BindingInStmtExpr` are the richest modern cases, especially for dependent `decltype(({}))` and statement-expression-based structured binding counting.
