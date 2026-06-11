# Research: sources/llvm-project/clang/test/AST/ast-print-attr-knr.c

Source group: `group-005031-4251dbe5ccfd`
Grouped report: `Docs/researches/groups/group-005031-4251dbe5ccfd_research.md`

## `sources/llvm-project/clang/test/AST/ast-print-attr-knr.c`
Purpose: verifies AST pretty-printing of attributes on K&R-style C function definitions under `-std=c89 -fms-extensions`. Important symbols are `knr` and `knr2`, testing both parameter and function attributes and their printed placement. Study note: this is a printer-layout regression for legacy syntax that Clang still accepts.
