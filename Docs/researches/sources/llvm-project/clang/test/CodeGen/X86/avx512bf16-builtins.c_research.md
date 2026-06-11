# Research: sources/llvm-project/clang/test/CodeGen/X86/avx512bf16-builtins.c

Source group: `group-005725-845372dd3a65`
Grouped report: `Docs/researches/groups/group-005725-845372dd3a65_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/avx512bf16-builtins.c`
Purpose: verifies AVX-512 BF16 intrinsic lowering and constexpr behavior for the conversions that are constant-foldable.

Important symbols/configuration: `RUN:` matrix covers C/C++, x86/x86_64, and experimental constant interpreter with `+avx512bf16`. Includes `<immintrin.h>` and `builtin_test_helpers.h`. Key wrappers test `_mm_cvtsbh_ss`, `_mm512_cvtne2ps_pbh`, `_mm512_cvtneps_pbh`, `_mm512_dpbf16_ps`, and `_mm512_cvtpbh_ps`, plus masked and maskz variants. `CHECK` expects BF16-specific LLVM intrinsics such as `llvm.x86.avx512bf16.cvtne2ps2bf16.512`, `...cvtneps2bf16.512`, and `...dpbf16ps.512`, along with `fpext` and `select` for conversion/masking.

Dependencies/integration role: frontend lowering coverage for the BF16 extension, including the BF16 element type (`bfloat`) and opaque vector aliases like `__m512bh`/`__m256bh`. It ensures masked forms are expressed as post-operation `select`s in IR.

Risks: BF16 support depends on target feature plumbing and on the compiler’s internal `bfloat` type handling. The tests are likely sensitive to how Clang represents BF16 vectors in IR and to whether conversions are folded directly or preserved as intrinsics.

Study notes: the file is small but high-signal. Focus on the distinction between scalar BF16-to-float (`fpext`), packed narrowing conversions to BF16 (target intrinsics), and BF16 dot-product accumulation into FP32.
