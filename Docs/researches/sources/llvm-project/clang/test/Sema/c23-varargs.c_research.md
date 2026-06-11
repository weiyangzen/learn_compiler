# Research: sources/llvm-project/clang/test/Sema/c23-varargs.c

Source group: `group-006051-906907c1e9a5`
Grouped report: `Docs/researches/groups/group-006051-906907c1e9a5_research.md`

## `sources/llvm-project/clang/test/Sema/c23-varargs.c`
Purpose: validate `__builtin_c23_va_start` and the C23 `va_start` macro behavior versus pre-C23 modes. Important coverage includes minimum/maximum arity, optional second argument, warning when the second argument is not the last named parameter, and split expectation sets for older standards where the builtin is unknown and the macro form diagnoses at preprocessing level. Dependencies/config: C23 and C17, multiple triples, freestanding mode, and `<stdarg.h>`. Study note: this file is mainly about language-version-dependent diagnostics, not ABI layout.
