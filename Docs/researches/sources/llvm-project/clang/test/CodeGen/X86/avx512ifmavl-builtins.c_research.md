# Research: sources/llvm-project/clang/test/CodeGen/X86/avx512ifmavl-builtins.c

Source group: `group-005728-feb3b24f3f9e`
Grouped report: `Docs/researches/groups/group-005728-feb3b24f3f9e_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/avx512ifmavl-builtins.c`
- Purpose: Same IFMA coverage as above, but for AVX-512VL 128-bit and 256-bit forms.
- Configuration: requires both `+avx512ifma` and `+avx512vl`; tested in C/C++, 32/64-bit Darwin, with and without the experimental constant interpreter.
- Important symbols: `_mm_madd52{hi,lo}_epu64`, `_mm256_madd52{hi,lo}_epu64`, and masked/maskz variants. Expected LLVM intrinsics are the `128` and `256` forms of `vpmadd52h/l.uq`.
- Dependencies: `<immintrin.h>` and `builtin_test_helpers.h`; mask types vary by lane width but stay in `__mmask8`.
- Integration role: proves Clang maps VL IFMA intrinsics to the correct narrower LLVM intrinsics and preserves lane masks through `select`.
- Risks: only a subset of masks is exercised (`0x0`, `0x2`, `0xA`, `0xF`, `0x5`), so full lane-mask decoding is not exhaustively covered. Numeric examples are compact but not comprehensive for carry/overflow corner cases.
- Study notes: the file is structured as paired 128-bit and 256-bit tests for high and low forms, then their masked variants. Good reference for how VL intrinsics reuse the same semantic model as the 512-bit IFMA tests.
