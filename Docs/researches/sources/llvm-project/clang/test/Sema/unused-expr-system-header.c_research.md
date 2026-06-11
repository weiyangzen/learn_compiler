# Research: sources/llvm-project/clang/test/Sema/unused-expr-system-header.c

Source group: `group-006057-871369dad0fa`
Grouped report: `Docs/researches/groups/group-006057-871369dad0fa_research.md`

## `sources/llvm-project/clang/test/Sema/unused-expr-system-header.c`
- Purpose: checks how unused-expression diagnostics behave when expressions originate from macros in a system header.
- Important symbols/configuration: includes `<unused-expr-system-header.h>` and invokes `POSSIBLY_BAD_MACRO`, `STATEMENT_EXPR_MACRO`, and `COMMA_MACRO_*`.
- Dependencies/integration: `%clang_cc1 -isystem %S/Inputs`; warnings should attach only where the macro argument, not the system-header body, is the meaningful source.
- Risks/study notes: useful for understanding system-header suppression boundaries.
