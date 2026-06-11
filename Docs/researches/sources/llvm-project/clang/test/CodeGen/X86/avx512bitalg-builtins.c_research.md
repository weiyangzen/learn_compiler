# Research: sources/llvm-project/clang/test/CodeGen/X86/avx512bitalg-builtins.c

Source group: `group-005725-845372dd3a65`
Grouped report: `Docs/researches/groups/group-005725-845372dd3a65_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/avx512bitalg-builtins.c`
Purpose: tests AVX-512 BITALG intrinsic lowering, especially popcount over packed lanes and bitshuffle mask generation, with constexpr validation.

Important symbols/configuration: `RUN:` matrix covers C/C++, x86/x86_64, and experimental constant interpreter with `+avx512bitalg`. Includes `<immintrin.h>` and `builtin_test_helpers.h`. `test_mm512_popcnt_epi16`/`epi8` expect generic `llvm.ctpop` vector intrinsics; masked and maskz variants require a following `select`. `test_mm512_bitshuffle_epi64_mask` and masked form expect the target-specific intrinsic `llvm.x86.avx512.vpshufbitqmb.512`, with mask application implemented as an `and` for the masked form.

Dependencies/integration role: demonstrates Clang’s split lowering strategy: generic LLVM IR for popcount, x86-specific intrinsic for bitshuffle-mask instructions. It also covers AVX-512 mask return types (`__mmask64`).

Risks: popcount tests are sensitive to whether Clang prefers generic IR or an x86 intrinsic; current policy is generic. The bitshuffle tests pin a specific target intrinsic name, so backend intrinsic renames or signature changes would break them. Constexpr coverage here also constrains exact bit numbering semantics.

Study notes: the contrast between ctpop lowering and `vpshufbitqmb` lowering is the key pattern: use generic IR when semantics are portable, use x86 intrinsics when the operation has no clean target-independent LLVM primitive.
