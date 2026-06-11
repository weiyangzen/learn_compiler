# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_bfsub.c

Source group: `group-005157-7c71fadce08c`
Grouped report: `Docs/researches/groups/group-005157-7c71fadce08c_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_bfsub.c`
Purpose: mirrors `bfmul` but for BF16 subtraction via `svsub` and scalar `svsub_n` forms. Important configuration is identical `MODE_ATTR` and `SVE_ACLE_FUNC`; IR checks distinguish merge/zero/undisturbed policies through `fsub`, `select`+`fsub`, and `fsub.u`, with scalar arguments splatted first. Dependencies are `arm_sve.h`, BF16 target feature `+sve-b16b16`, and the same C/C++ plus overloaded-form matrix. Integration role is regression coverage for masked BF16 arithmetic lowering consistency across different ops. Risks: masked-policy regressions and scalar splat generation are the high-value checks. Study note: useful for spotting shared CodeGen patterns that should likely come from common ACLE lowering codepaths.
