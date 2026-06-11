# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_bfmlsl.c

Source group: `group-005157-7c71fadce08c`
Grouped report: `Docs/researches/groups/group-005157-7c71fadce08c_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_bfmlsl.c`
Purpose: CodeGen coverage for `svbfmlslb[_lane]_f32` and `svbfmlslt[_lane]_f32`, ensuring ACLE BF16 multiply-subtract-long intrinsics map to `llvm.aarch64.sve.bfmlslb`, `.bfmlslb.lane`, `.bfmlslt`, and `.bfmlslt.lane`. Important symbols are `ATTR` for SME/SVE streaming attributes and `SVE_ACLE_FUNC` for overloaded vs non-overloaded entry points. Dependencies are `arm_sve.h`, AArch64 target registration, and feature combinations `+sve/+sve2/+sve2p1` or `+sme/+sme2`; integration role is validating frontend builtin selection and ABI behavior in both C and C++. Main risks covered are wrong intrinsic selection between bottom/top forms, lost streaming annotations, and immediate-lane encoding drift (`7`). Study note: this file is a good minimal example of how Clang tests ACLE name mangling plus direct intrinsic lowering for lane-immediate BF16 ops.
