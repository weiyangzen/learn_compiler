# Research: sources/llvm-project/clang/test/CodeGen/AArch64/fp8-extract.c

Source group: `group-005104-7b850f459fcf`
Grouped report: `Docs/researches/groups/group-005104-7b850f459fcf_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/fp8-extract.c`
- Purpose: regression test for extracting an element from an FP8 vector and passing it as scalar `__mfp8` without internal compiler failure.
- Important symbols/configuration: `test_var(__Mfloat8x16_t v, int i)` and `test_cst(__Mfloat8x16_t v)` call a local `g(__mfp8)`; checks `extractelement` for variable index and `shufflevector` for constant index.
- Dependencies: `arm_neon.h`, `+neon`, mem2reg+instcombine; C and C++ variants both covered.
- Integration role: exercises scalarization path from `<16 x i8>` vector storage into single-element FP8 scalar ABI form `<1 x i8>`.
- Risks/study notes: this is specifically about IR construction for scalar FP8 values; study the `insertelement poison, i8 ..., 0` pattern as the scalar wrapper representation.
