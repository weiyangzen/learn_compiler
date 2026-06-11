# Research: sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/avx512vlbf16-builtins.c

Source group: `group-005066-cc595568ff22`
Grouped report: `Docs/researches/groups/group-005066-cc595568ff22_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/avx512vlbf16-builtins.c`
Purpose: verifies AVX512BF16 narrowing conversions from float to bf16 for VL-sized forms, including merge-masked and zero-masked variants.

Important symbols/configuration: target features are `+avx512f +avx512vl +avx512bf16`; all checks focus on calls to wrapper functions and the backend intrinsics `llvm.x86.avx512bf16.cvtneps2bf16.{512,256}` and `llvm.x86.avx512bf16.mask.cvtneps2bf16.128`.

Dependencies/integration role: depends on `<immintrin.h>` and native `bfloat` vector types in LLVM IR. Integration role is narrow but important: it verifies ABI/type plumbing for bf16 vector results and that mask width changes across 128/256/512-bit forms are preserved.

Risks: CIR checks are high-level wrapper-call checks, so they provide less structural coverage than files that inspect arithmetic/select internals; 128-bit forms use different intrinsic names (`mask.cvtneps2bf16.128`) than 256/512 forms, which is easy to regress.

Study notes: this file shows three lowering styles by width: direct 512/256 conversion intrinsics and a special masked 128-bit intrinsic that consumes `<4 x float>` plus passthrough bf16 vector and mask lanes.
