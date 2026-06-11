# Research: sources/llvm-project/clang/test/Sema/PowerPC/builtins-ppc-error.c

Source group: `group-006041-20cea94e63dc`
Grouped report: `Docs/researches/groups/group-006041-20cea94e63dc_research.md`

## `sources/llvm-project/clang/test/Sema/PowerPC/builtins-ppc-error.c`
Purpose: broad negative test for PPC/VSX/Altivec builtins requiring constant immediates, matching vector types, and correct arity. Important symbols include `vec_insert4b`, `vec_xxpermdi`, `vec_xxsldwi`, `vec_ctf`/`vec_cts`/`vec_ctu`, `__builtin_unpack_vector_int128`, and `vec_dst*`. Role: this is a catch-all semantic validator for many existing builtin families; study note: the recurring theme is “immediate operand must be compile-time constrained”.
