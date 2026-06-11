# Research: sources/llvm-project/clang/test/CodeGen/X86/vaes-builtins.c

Source group: `group-005735-6c98b9652032`
Grouped report: `Docs/researches/groups/group-005735-6c98b9652032_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/vaes-builtins.c`
- Purpose: codegen coverage for VAES 256-bit and AVX512 512-bit AES round intrinsics.
- Key symbols/config: `_mm256_aesenc_epi128`, `_mm256_aesenclast_epi128`, `_mm256_aesdec_epi128`, `_mm256_aesdeclast_epi128`, and `__AVX512F__`-guarded `_mm512_*` variants; run lines require `+vaes`, optionally `+avx512f`.
- Dependencies/integration: uses `<immintrin.h>`; checks lowering to `llvm.x86.aesni.*.256` and `*.512`.
- Risks/study notes: feature composition is central: VAES enables 256-bit forms, while 512-bit forms also require AVX512F. Good reference for width-specific AESNI intrinsic naming in LLVM IR.
