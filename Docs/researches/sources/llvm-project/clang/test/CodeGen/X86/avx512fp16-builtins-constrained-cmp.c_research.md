# Research: sources/llvm-project/clang/test/CodeGen/X86/avx512fp16-builtins-constrained-cmp.c

Source group: `group-005727-0cc24dde53e9`
Grouped report: `Docs/researches/groups/group-005727-0cc24dde53e9_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/avx512fp16-builtins-constrained-cmp.c`
Purpose: strict-FP codegen test for AVX512-FP16 compare-mask intrinsics.

Important symbols/configuration:
- Built with `-ffp-exception-behavior=strict`, `-ffreestanding`, `-flax-vector-conversions=none`, `+avx512fp16`, `+avx512vl`.
- Covers `_mm_cmp_ph_mask`, `_mm256_cmp_ph_mask`, `_mm512_cmp_round_ph_mask`, and masked variants.
- Enumerates comparison immediates across the full predicate space (`0`..`31`) and checks the exact intrinsic operand encoding.

Dependencies:
- `<immintrin.h>` for AVX512-FP16 intrinsics.
- LLVM target intrinsics `llvm.x86.avx512fp16.mask.cmp.ph.{128,256,512}`.

Integration role:
- Ensures Clang lowers compare builtins directly to target intrinsics with the right lane width, mask width, predicate immediate, and optional rounding immediate.
- Confirms masked and unmasked forms preserve the same predicate encoding.

Risks:
- Highly repetitive; omissions or copy/paste mistakes are easy to miss.
- The test is tightly coupled to exact intrinsic names and immediate numbering.

Study notes:
- 128-bit compares map to `<8 x half>`/`__mmask8`, 256-bit to `<16 x half>`/`__mmask16`, 512-bit to `<32 x half>`/`__mmask32`.
- Rounded 512-bit compare forms add the final rounding immediate (`i32 8` for `_MM_FROUND_NO_EXC` in these checks).
- This file validates target-intrinsic lowering, not generic `fcmp` formation.
