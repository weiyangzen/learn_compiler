# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_fp_reduce.c

Source group: `group-005157-7c71fadce08c`
Grouped report: `Docs/researches/groups/group-005157-7c71fadce08c_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_fp_reduce.c`
Purpose: tests floating “qv” reduction intrinsics returning fixed-width Neon vectors: `svaddqv`, `svmaxqv`, `svminqv`, `svmaxnmqv`, `svminnmqv`. Important symbols are `ATTR` and `SVE_ACLE_FUNC`; key IR detail is conversion from `svbool_t` to lane-width-specific predicates and return types like `float16x8_t`, `float32x4_t`, `float64x2_t`. Dependencies are both `arm_neon.h` and `arm_sve.h`, since results are Neon vectors, plus SVE2.1/SME2.1 feature mixes. Integration role is validating cross-ISA ABI behavior: scalable SVE inputs reduced into fixed Neon outputs. Risks: predicate narrowing, exact intrinsic name selection (`max` vs `maxnm`), and ABI mismatches at the SVE/Neon boundary. Study note: this file is valuable for understanding where ACLE APIs deliberately bridge scalable and fixed-size vector worlds.
