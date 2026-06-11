# Research: sources/llvm-project/clang/test/AST/ast-print-bool.c

Source group: `group-005031-4251dbe5ccfd`
Grouped report: `Docs/researches/groups/group-005031-4251dbe5ccfd_research.md`

## `sources/llvm-project/clang/test/AST/ast-print-bool.c`
Purpose: checks that AST printing preserves the correct source-level spelling of `bool` versus `_Bool` across C/C++ modes and after diagnostics. Important configuration is the macro-controlled `DEF_BOOL_CBOOL` / `DEF_BOOL_INT` modes and optional `DIAG` warning path; symbols are just globals `i` and `j` plus `fn()`. Integration role: guards printing-policy state so a diagnostic does not permanently change `_Bool` rendering.
