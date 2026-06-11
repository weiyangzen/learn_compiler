# Research: sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/avx10_2_512bf16-builtins.c

Source group: `group-005065-517b6767c829`
Grouped report: `Docs/researches/groups/group-005065-517b6767c829_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/avx10_2_512bf16-builtins.c`
Purpose: tests AVX10.2 512-bit bf16 builtins, especially fpclass mask queries.

Important symbols/configuration: feature `+avx10.2-512`; functions are `_mm512_undefined_pbh`, `_mm512_mask_fpclass_pbh_mask`, and `_mm512_fpclass_pbh_mask`. CIR checks `x86.avx10.fpclass.bf16.512`, mask bitcasts between `!u32i` and `<32 x i1>`, and vector `and`.

Dependencies/integration role: depends on new bf16 vector types from `<immintrin.h>` and validates CIR support for mask-register semantics on AVX10.2 builtins.

Risks/study notes: undefined-payload handling is again represented as zero here. Mask bitcasting is the semantic core; any change in how `__mmask32` is materialized would affect many similar tests.
