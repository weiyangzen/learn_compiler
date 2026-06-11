# Research: sources/llvm-project/clang/test/AST/ast-dump-openmp-begin-declare-variant_7.c

Source group: `group-005018-3e5835c8c185`
Grouped report: `Docs/researches/groups/group-005018-3e5835c8c185_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-begin-declare-variant_7.c`
- **Purpose:** Confirms name visibility rules around variant-only declarations: variant-scope definitions should not make `not_OK` callable outside the variant region, while declared names remain valid.
- **Important symbols/config:** `OK_1` is predeclared, `OK_3` is postdeclared, `not_OK` exists only in the variant block. `test` intentionally errors on `not_OK()`; C gets an implicit-function-declaration style error, C++ gets unresolved lookup/recovery.
- **Dependencies/integration:** Combines OpenMP variant scoping with language-specific undeclared-function diagnostics.
- **Risks/study notes:** Good reminder that `begin declare variant` is not a namespace-export mechanism. The AST around the error also shows how Clang represents failed lookup differently in C vs C++.
