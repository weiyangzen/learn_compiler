# Research: sources/llvm-project/clang/test/CodeGen/transparent-union-redecl.c

Source group: `group-005776-1bf0a72588ea`
Grouped report: `Docs/researches/groups/group-005776-1bf0a72588ea_research.md`

## `sources/llvm-project/clang/test/CodeGen/transparent-union-redecl.c`
Purpose: tests redeclaration compatibility when transparent unions and plain scalar parameters are mixed, including K&R syntax. Symbols `TU`, `f0`-`f3`, and `knrStyle` show when IR uses union coercion vs plain `i32`; risk is ABI instability when merging redeclarations.
