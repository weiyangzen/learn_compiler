# Research: sources/llvm-project/clang/test/OpenMP/taskyield_ast_print.cpp

Source group: `group-005984-0967e645b06a`
Grouped report: `Docs/researches/groups/group-005984-0967e645b06a_research.md`

## `sources/llvm-project/clang/test/OpenMP/taskyield_ast_print.cpp`
- Purpose: AST printer/PCH round-trip coverage for `#pragma omp taskyield`.
- Important symbols/config: `tmain<T>` and `main` each place `taskyield` before a return expression; `CHECK` lines require the directive to print back verbatim for template and instantiated forms.
- Integration/risk/study notes: narrow in scope, but useful as the printer baseline for a directive with no clauses and no body association.
