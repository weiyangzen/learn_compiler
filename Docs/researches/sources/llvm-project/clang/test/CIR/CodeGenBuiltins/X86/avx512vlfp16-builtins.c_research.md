# Research: sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/avx512vlfp16-builtins.c

Source group: `group-005067-69c6cf79f07d`
Grouped report: `Docs/researches/groups/group-005067-69c6cf79f07d_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/avx512vlfp16-builtins.c`
- Purpose: regression test for AVX512VL+AVX512FP16 reduction intrinsics, proving CIR, CIR->LLVM, and legacy Clang codegen all lower `_mm{,256}_reduce_{add,mul,max,min}_ph` correctly for `_Float16` vectors.
- Key symbols/config: `__m128h` and `__m256h` inputs from `<immintrin.h>`; RUN lines require `-target-feature +avx512vl +avx512fp16`, `-ffreestanding`, and both C/C++ modes. Checks target `llvm.vector.reduce.fadd/fmul/fmax/fmin` with identity constants `-0.0` and `1.0`.
- Integration/risk/study notes: this is mainly a mapping test from frontend builtin wrappers to LLVM reduction intrinsics and CIR intrinsic calls. Important semantic detail is fast-math/flag behavior: `reassoc` is expected for add/mul and `nnan` for min/max in OGCG, so mismatched FMF propagation would break parity.
