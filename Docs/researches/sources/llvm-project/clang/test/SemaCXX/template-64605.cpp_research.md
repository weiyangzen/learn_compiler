# Research: sources/llvm-project/clang/test/SemaCXX/template-64605.cpp

Source group: `group-006077-94f2e26d315d`
Grouped report: `Docs/researches/groups/group-006077-94f2e26d315d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/template-64605.cpp`
Purpose: AST regression test for preserving floating-point environment / rounding flags through template instantiation. Important symbols: `#pragma STDC FENV_ACCESS ON`, template `b_64605`, and `FileCheck` patterns matching `ImplicitCastExpr ... RoundingMath=1 AllowFEnvAccess=1`. Dependencies/integration: uses `-ast-dump` rather than `-verify`; validates semantic attributes attached to casts survive instantiation. Risks/study notes: this is about AST metadata fidelity, not diagnostics.
