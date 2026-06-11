# Research: sources/llvm-project/clang/test/AST/ast-dump-invalid-initialized.cpp

Source group: `group-005017-87b6d30f72cd`
Grouped report: `Docs/researches/groups/group-005017-87b6d30f72cd_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-invalid-initialized.cpp`
- Purpose: invalid-AST regression test centered on initialized declarations and decomposition declarations.
- Important symbols/configuration: exercises bad object construction (`A a1`, `const A a2`, forward-declared incomplete type `b2`), failed `auto` deduction (`b3`-`b5`), and malformed structured bindings in `GH72198`/`GH67495`. Checks focus on `VarDecl invalid` and `DecompositionDecl invalid`.
- Integration/risk/study notes: this file validates that invalidity propagates to decl nodes even when partial structure is preserved. Risk is recovery-policy churn, especially for auto deduction and structured-binding diagnostics.
