# Research: sources/llvm-project/clang/test/Preprocessor/macro_fn_varargs_named.c

Source group: `group-006027-01c34e4e47d1`
Grouped report: `Docs/researches/groups/group-006027-01c34e4e47d1_research.md`

## `sources/llvm-project/clang/test/Preprocessor/macro_fn_varargs_named.c`
Purpose: covers GCC named variadic syntax `c...` and comma-swallow interaction. Important symbols are `A(b, c...)` and `B(b, c...)`. Integration role: tests older GNU named-varargs parsing and `## c` elision when omitted. Study note: useful for compatibility behavior that differs from ISO `__VA_ARGS__` style.
