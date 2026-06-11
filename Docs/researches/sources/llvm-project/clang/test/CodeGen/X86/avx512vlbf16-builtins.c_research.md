# Research: sources/llvm-project/clang/test/CodeGen/X86/avx512vlbf16-builtins.c

Source group: `group-005729-15f7e5986cc7`
Grouped report: `Docs/researches/groups/group-005729-15f7e5986cc7_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/avx512vlbf16-builtins.c`

Purpose: Clang CodeGen regression test for AVX-512 BF16 intrinsics when `+avx512bf16` and `+avx512vl` are enabled. It checks both IR lowering and constexpr folding across C/C++, 32/64-bit Apple Darwin triples, and the normal vs `-fexperimental-new-constant-interpreter` paths.

Important symbols/configuration:
- `RUN:` lines invoke `%clang_cc1` with `-ffreestanding`, `-flax-vector-conversions=none`, `-Wall -Werror`, and target features `+avx512bf16 +avx512vl`, then pipe IR to `FileCheck`.
- Includes `immintrin.h` for user-facing x86 intrinsics and `builtin_test_helpers.h` for `TEST_CONSTEXPR` and vector match helpers.
- Coverage is organized by intrinsic family:
  - BF16 conversion pair intrinsics: `_mm*_cvtne2ps_pbh`, `_mm*_mask*_cvtne2ps_pbh` -> `@llvm.x86.avx512bf16.cvtne2ps2bf16.{128,256,512}` plus `select` for masking.
  - Narrow conversion intrinsics: `_mm*_cvtneps_pbh`, masked variants -> `@llvm.x86.vcvtneps2bf16*` or `@llvm.x86.avx512bf16.mask.cvtneps2bf16.128`.
  - Dot-product intrinsics: `_mm*_dpbf16_ps`, masked variants -> `@llvm.x86.avx512bf16.dpbf16ps.{128,256}`.
  - Scalar/special cases: `_mm_cvtness_sbh` checks scalar-to-`__bf16` lowering via a masked vector intrinsic.
  - BF16-to-float expansion: `_mm*_cvtpbh_ps`, masked variants verify `fpext`, `shufflevector`, and `select` patterns.
- `TEST_CONSTEXPR(...)` lines validate constant-evaluable behavior for the conversion intrinsics, not just runtime lowering.

Dependencies/integration role:
- Depends on Clang’s x86 intrinsic headers mapping C intrinsics onto LLVM IR intrinsics and vector IR idioms.
- Integrates with LLVM’s lit/FileCheck test harness; this file is a backend-contract test for frontend intrinsic lowering and constexpr interpreter behavior.

Risks:
- Checks are intentionally IR-shape-sensitive; backend or header refactors that preserve semantics but change exact intrinsic names or masking strategy can break the test.
- Mask width handling is subtle here: some APIs take `__mmask8` while the checked IR uses `<4 x i1>` or `<8 x i1>` depending on element count after narrowing/packing.
- `_mm_cvtness_sbh` is indirectly checked through a vector intrinsic call pattern; if scalar lowering is reimplemented differently, this test may need coordinated updates.

Study notes:
- This file is useful for understanding how Clang models BF16 x86 intrinsics: true target intrinsics are used for narrowing/dot-product operations, while simple BF16-to-float expansion is emitted as generic IR (`fpext`/`shufflevector`/`select`).
- The masked tests show two different implementation styles: some intrinsics have dedicated masked LLVM intrinsics, others are emitted as an unmasked intrinsic followed by IR `select`.
