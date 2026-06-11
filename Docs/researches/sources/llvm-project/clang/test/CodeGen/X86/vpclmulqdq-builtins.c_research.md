# Research: sources/llvm-project/clang/test/CodeGen/X86/vpclmulqdq-builtins.c

Source group: `group-005736-0bcbeaec570c`
Grouped report: `Docs/researches/groups/group-005736-0bcbeaec570c_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/vpclmulqdq-builtins.c`
Purpose: CodeGen and constexpr coverage for VPCLMULQDQ intrinsics on 256-bit and AVX512 512-bit vectors. Important symbols/config: `test_mm256_clmulepi64_epi128`, gated `test_mm512_clmulepi64_epi128`, many `TEST_CONSTEXPR` cases over imm8 selectors `0x00/0x01/0x10/0x11`, `+vpclmulqdq`, optional `+avx512f`, C/C++, and experimental constant interpreter runs. Dependencies/integration: `<immintrin.h>` and `builtin_test_helpers.h`; checks lowering to `llvm.x86.pclmulqdq.256/512` and lane-local carryless multiply semantics. Risks/study notes: comments show intentionally removed “all bits set” cases due complexity, so coverage emphasizes representative lane independence and upper-half result behavior rather than exhaustive polynomial identities.
