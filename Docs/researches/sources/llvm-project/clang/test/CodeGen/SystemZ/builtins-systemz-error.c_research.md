# Research: sources/llvm-project/clang/test/CodeGen/SystemZ/builtins-systemz-error.c

Source group: `group-005716-98b70ae6d7f6`
Grouped report: `Docs/researches/groups/group-005716-98b70ae6d7f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/SystemZ/builtins-systemz-error.c`
Purpose: Diagnostic test for invalid `__builtin_tabort` immediate values. Important configuration is `-fsyntax-only -verify` on zEC12; the only symbol is `test1`. Integration role is semantic checking of immediate-range constraints before codegen. Risk/study note: since there is no IR output, this file only guards parser/sema diagnostics.
