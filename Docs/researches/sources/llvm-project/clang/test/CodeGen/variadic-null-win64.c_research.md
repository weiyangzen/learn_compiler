# Research: sources/llvm-project/clang/test/CodeGen/variadic-null-win64.c

Source group: `group-005776-1bf0a72588ea`
Grouped report: `Docs/researches/groups/group-005776-1bf0a72588ea_research.md`

## `sources/llvm-project/clang/test/CodeGen/variadic-null-win64.c`
Purpose: verifies Win64’s special widening of null pointer constants in prototyped variadic calls, but not in K&R/unprototyped calls. Symbols `v`, `kr`, and `f` make the ABI split explicit; risk is generating an `i32 0` null in Win64 varargs where `i64 0` is required.
