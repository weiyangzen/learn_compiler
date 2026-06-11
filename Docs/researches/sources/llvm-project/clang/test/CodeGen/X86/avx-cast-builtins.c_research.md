# Research: sources/llvm-project/clang/test/CodeGen/X86/avx-cast-builtins.c

Source group: `group-005723-544a18ed316a`
Grouped report: `Docs/researches/groups/group-005723-544a18ed316a_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/avx-cast-builtins.c`
- Purpose: assembly-level test that widening cast intrinsics between XMM/YMM/ZMM vector types are codegen no-ops at `-O3`.
- Configuration: requires `+avx`, `+avx512f`, and `+avx512fp16`; checks textual assembly with FileCheck rather than LLVM IR.
- Important symbols: `test_mm256_cast*128_*256`, `test_mm512_cast*128/*256_*512`, including FP16 forms like `__m128h`, `__m256h`, `__m512h`.
- Dependencies: `<immintrin.h>` and backend register allocation comments such as `# kill: def $xmm0 killed $xmm0 def $ymm0`.
- Integration role: protects the backend contract that pure reinterpret/widen casts should stay as register class changes with no extra moves or instructions.
- Risks/study notes: fragile against assembly-comment formatting changes, but high value for ABI/register-transfer correctness across AVX and AVX-512 widths.
