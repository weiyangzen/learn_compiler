# Research: sources/llvm-project/clang/test/Sema/c2x-noreturn.c

Source group: `group-006051-906907c1e9a5`
Grouped report: `Docs/researches/groups/group-006051-906907c1e9a5_research.md`

## `sources/llvm-project/clang/test/Sema/c2x-noreturn.c`
Purpose: C23 `[[noreturn]]` and legacy `_Noreturn` support, including `__has_c_attribute` values, deprecation of `[[_Noreturn]]`, subject/argument-list errors, and interaction with `<stdnoreturn.h>`. Dependencies/config: compared in C2x and C17, with deprecation warnings optionally suppressed. Integration role: attribute spelling compatibility and diagnostics across standard/library forms. Study note: this file is as much about preprocessor and header integration as about function semantics.
