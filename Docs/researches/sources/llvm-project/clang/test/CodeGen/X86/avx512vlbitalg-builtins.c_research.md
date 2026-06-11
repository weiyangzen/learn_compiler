# Research: sources/llvm-project/clang/test/CodeGen/X86/avx512vlbitalg-builtins.c

Source group: `group-005729-15f7e5986cc7`
Grouped report: `Docs/researches/groups/group-005729-15f7e5986cc7_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/avx512vlbitalg-builtins.c`

Purpose: Clang CodeGen and constexpr regression test for AVX-512 BITALG intrinsics under `+avx512bitalg +avx512vl`. It verifies that population-count and bitshuffle-mask intrinsics lower to the expected LLVM IR and remain constexpr-friendly in both legacy and experimental constant interpreters.

Important symbols/configuration:
- `RUN:` matrix mirrors the BF16 test: C/C++, x86_64/i386 Darwin, `-ffreestanding`, `-flax-vector-conversions=none`, `-Wall -Werror`, with and without `-fexperimental-new-constant-interpreter`.
- Includes `immintrin.h` and `builtin_test_helpers.h`.
- Popcount coverage:
  - `_mm256_popcnt_epi16`, `_mm_popcnt_epi16` and masked forms lower to `@llvm.ctpop.v16i16` / `@llvm.ctpop.v8i16` plus `select` for masks.
  - `_mm256_popcnt_epi8`, `_mm_popcnt_epi8` and masked forms lower to `@llvm.ctpop.v32i8` / `@llvm.ctpop.v16i8`.
- Bitshuffle coverage:
  - `_mm256_bitshuffle_epi64_mask`, `_mm_bitshuffle_epi64_mask` lower to `@llvm.x86.avx512.vpshufbitqmb.{256,128}`.
  - Masked forms check explicit `and <N x i1>` behavior, confirming that user masks are applied after intrinsic result generation.
- `TEST_CONSTEXPR` cases validate exact compile-time results for both popcount elementwise outputs and packed bitshuffle mask values like `0x55ff0101` / `0x0101`.

Dependencies/integration role:
- Relies on intrinsic header definitions to translate Intel-style APIs into either generic LLVM IR (`ctpop`) or x86-specific LLVM intrinsics (`vpshufbitqmb`).
- Serves as a frontend/backbone ABI test: it ensures Clang preserves vector widths, mask semantics, and constexpr support expected by downstream users of these intrinsics.

Risks:
- Because popcount uses generic `llvm.ctpop`, this test encodes an implementation choice; a future change to lower through a target intrinsic or different IR wrapper would require test updates.
- Masked bitshuffle checks depend on an `and` of mask vectors rather than a `select`; that distinction is semantically important and easy to regress during intrinsic-header or CodeGen refactors.
- The dense constexpr literals are effective but brittle; mistakes in lane order or signed byte/halfword interpretation can silently invalidate expected values.

Study notes:
- This file is a good contrast case with BF16 tests: BITALG popcount is mostly generic IR lowering, while `bitshuffle_epi64_mask` is target-specific.
- The constexpr assertions document the lane-level semantics better than the `CHECK` lines alone, especially for mask-producing intrinsics where IR only shows boolean-vector operations.
