# Research: sources/llvm-project/clang/test/Sema/attr-overflow-behavior-format-strings.c

Source group: `group-006049-6f7c267cfa1e`
Grouped report: `Docs/researches/groups/group-006049-6f7c267cfa1e_research.md`

## `sources/llvm-project/clang/test/Sema/attr-overflow-behavior-format-strings.c`
Purpose: ensures overflow-behavior integer typedefs participate in `printf`/`scanf` format checking as their underlying integer types. Important symbols are `wrap_int`, `no_trap_long`, `wrap_byte`, `safe_longlong`; risk is false positives if format analysis forgets to strip or compare the overflow-behavior wrapper correctly.
