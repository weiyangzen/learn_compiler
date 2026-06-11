# Research: sources/llvm-project/clang/test/CodeGen/ubsan-noreturn.c

Source group: `group-005776-1bf0a72588ea`
Grouped report: `Docs/researches/groups/group-005776-1bf0a72588ea_research.md`

## `sources/llvm-project/clang/test/CodeGen/ubsan-noreturn.c`
Purpose: ensures `-fsanitize=unreachable` still emits the builtin-unreachable handler inside a `noreturn` function definition. `f` is the only symbol; risk is noreturn analysis short-circuiting sanitizer emission.
