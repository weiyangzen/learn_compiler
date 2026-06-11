# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-quadword-char.c

Source group: `group-005172-3829a2166721`
Grouped report: `Docs/researches/groups/group-005172-3829a2166721_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-quadword-char.c`
- Purpose: checks that the `_c` quadword builtins accepting/returning `vector unsigned char` still lower through 128-bit integer Altivec intrinsics via bitcasts.
- Configuration: Power8 vector + ISA 2.07, optimized, tested on Linux BE/LE and AIX.
- Important symbols: six wrappers for `__builtin_altivec_vaddeuqm_c`, `vaddcuq_c`, `vaddecuq_c`, `vsubeuqm_c`, `vsubcuq_c`, and `vsubecuq_c`.
- Dependencies: `<altivec.h>` and LLVM intrinsics operating on `<1 x i128>`.
- Integration role: verifies one ABI-facing spelling layer where byte vectors are the source-language API but 128-bit arithmetic is the IR-level implementation.
- Risks: the test assumes exact `bitcast -> intrinsic -> bitcast` lowering. If Clang starts preserving `<16 x i8>` longer or uses different canonical types, checks will need updating.
- Study notes: this file pairs well with the other quadword tests because it shows the char-vector API surface independent of whether the source uses explicit `__int128`.
