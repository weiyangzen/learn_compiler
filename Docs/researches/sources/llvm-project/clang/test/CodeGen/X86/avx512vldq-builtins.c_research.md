# Research: sources/llvm-project/clang/test/CodeGen/X86/avx512vldq-builtins.c

Source group: `group-005731-decad369b076`
Grouped report: `Docs/researches/groups/group-005731-decad369b076_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/avx512vldq-builtins.c`
- Purpose: broad CodeGen coverage for AVX512VL+AVX512DQ builtins, spanning 64-bit integer multiply, masked bitwise ops on `ps/pd`, 64-bit float/int conversions, range/reduce intrinsics, mov-mask conversions, broadcast/extract/insert helpers, and fpclass queries.
- Configuration: C/C++ on `x86_64`/`i386` Darwin with `-flax-vector-conversions=none`; rerun with the experimental constant interpreter for the same source.
- Important symbols: `_mm[_256]_mullo_epi64`, `_mm[_256]_mask{,z}_{and,andnot,or,xor}_{ps,pd}`, many `cvt*{epi,epu}64*` and `cvtt*` forms, `_mm[_256]_{range,reduce}_{ps,pd}`, `_mm[_256]_mov{epi*,m_epi*}_mask`, `_mm256_broadcast_*`, `_mm256_{extract,insert}*`, `_mm[_256]_fpclass_*_mask`; checks target generic IR (`mul`, `and`, `xor`, `sitofp`, `uitofp`, `shufflevector`, `select`) and x86 LLVM intrinsics where required.
- Dependencies: `immintrin.h` and `builtin_test_helpers.h`; constexpr checks are used selectively to confirm constant-foldable semantics for conversions, broadcasts, masks, and inserts/extracts.
- Integration role: acts as a header-to-IR conformance suite for many AVX512DQ/VL entry points, especially where the frontend chooses between generic LLVM IR and target-specific intrinsics.
- Risks/study notes: immediate-controlled builtins here are only sampled with fixed immediates, so this is mapping coverage rather than exhaustive behavioral validation; mask widths vary by lane type and are a recurrent source of subtle bugs; mov-mask tests are useful for understanding how sign bits become compact `__mmask8` values.
