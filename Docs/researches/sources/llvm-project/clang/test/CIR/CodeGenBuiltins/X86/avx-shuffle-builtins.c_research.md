# Research: sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/avx-shuffle-builtins.c

Source group: `group-005065-517b6767c829`
Grouped report: `Docs/researches/groups/group-005065-517b6767c829_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/avx-shuffle-builtins.c`
Purpose: focused AVX shuffle/insert regression after mem2reg, checking clean SSA lowering for `_mm256_insertf128_*`.

Important symbols/configuration: requires `x86-registered-target`, `+avx`, `-disable-O0-optnone`, and pipes through `opt -passes=mem2reg`. Functions cover `insertf128` for `pd`, `ps`, and `si256`, with both immediate positions `0` and `1`.

Dependencies/integration role: strengthens the same insertion/shuffle surface as `avx-builtins.c`, but with optimized IR expectations and explicit load/align checks in CIR/LLVM. It is good for validating post-promotion CIR shape.

Risks/study notes: because mem2reg is in the run line, these checks are sensitive to optimization pipeline changes. Bitcasts around `__m256i`/`__m128i` are key to study; integer forms shuffle via widened `i32` lanes before casting back.
