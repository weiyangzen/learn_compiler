# Research: sources/llvm-project/clang/test/Sema/PR2919-builtin-types-compat-strips-crv.c

Source group: `group-006041-20cea94e63dc`
Grouped report: `Docs/researches/groups/group-006041-20cea94e63dc_research.md`

## `sources/llvm-project/clang/test/Sema/PR2919-builtin-types-compat-strips-crv.c`
Purpose: checks `__builtin_types_compatible_p` strips top-level qualifiers through typedef chains. Important symbols are `T0`, `T1`, and the array bound using `const T1`. Role: very small but important type-canonicalization regression, mirrored under both the classic and experimental constant interpreters.
