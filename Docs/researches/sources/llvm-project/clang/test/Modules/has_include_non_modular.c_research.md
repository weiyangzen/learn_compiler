# Research: sources/llvm-project/clang/test/Modules/has_include_non_modular.c

Source group: `group-005838-576aa98aeaf5`
Grouped report: `Docs/researches/groups/group-005838-576aa98aeaf5_research.md`

## `sources/llvm-project/clang/test/Modules/has_include_non_modular.c`
Purpose: checks `__has_include("textual.h")` inside a module-owned header does not trigger non-modular-include errors. Role: preprocessor/module interaction regression. Risk: compile-only.
