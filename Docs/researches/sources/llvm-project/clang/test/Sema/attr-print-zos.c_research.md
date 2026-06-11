# Research: sources/llvm-project/clang/test/Sema/attr-print-zos.c

Source group: `group-006049-6f7c267cfa1e`
Grouped report: `Docs/researches/groups/group-006049-6f7c267cfa1e_research.md`

## `sources/llvm-project/clang/test/Sema/attr-print-zos.c`
Purpose: AST-printer test for z/OS pointer-width qualifiers such as `__ptr32`. It depends on `-ast-print -fzos-extensions` and checks canonical pretty-printing for variables and function signatures; this is ABI-printing coverage rather than diagnostics.
