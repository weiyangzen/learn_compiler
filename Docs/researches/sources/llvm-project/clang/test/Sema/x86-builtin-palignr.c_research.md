# Research: sources/llvm-project/clang/test/Sema/x86-builtin-palignr.c

Source group: `group-006061-fedbe540761f`
Grouped report: `Docs/researches/groups/group-006061-fedbe540761f_research.md`

## `sources/llvm-project/clang/test/Sema/x86-builtin-palignr.c`
Regression test for SSSE3/MMX intrinsic checking via `<tmmintrin.h>`. `test1` calls `_mm_alignr_pi8` with a non-constant shift and expects the builtin-constant diagnostic, so the dependency is intrinsic header lowering to `__builtin_ia32_psrldqi128_byteshift`.
