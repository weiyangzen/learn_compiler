# Research: sources/llvm-project/clang/test/Sema/PowerPC/builtins-ppc-xlcompat-vec-error.c

Source group: `group-006041-20cea94e63dc`
Grouped report: `Docs/researches/groups/group-006041-20cea94e63dc_research.md`

## `sources/llvm-project/clang/test/Sema/PowerPC/builtins-ppc-xlcompat-vec-error.c`
Purpose: range checking for XL-compatible masked vector load/store byte-count builtins. Important symbols are `__vec_ldrmb`, `__vec_strmb`, `__builtin_vsx_ldrmb`, and `__builtin_vsx_strmb`. Role: narrow but important coverage that both wrapper and builtin spellings share the same immediate validator.
