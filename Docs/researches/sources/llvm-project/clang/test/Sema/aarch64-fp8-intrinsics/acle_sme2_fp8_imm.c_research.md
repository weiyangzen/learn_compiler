# Research: sources/llvm-project/clang/test/Sema/aarch64-fp8-intrinsics/acle_sme2_fp8_imm.c

Source group: `group-006041-20cea94e63dc`
Grouped report: `Docs/researches/groups/group-006041-20cea94e63dc_research.md`

## `sources/llvm-project/clang/test/Sema/aarch64-fp8-intrinsics/acle_sme2_fp8_imm.c`
Purpose: immediate-range checks for SME FP8 matrix-accumulate builtins when the required feature families are present. Important symbols are `svmopa_za{16,32}_mf8_m_fpm` and `svmla_lane_za{16,32}_mf8_*_fpm`, with out-of-range negative and upper-bound cases. Role: semantic validator for lane/control arguments in ZA-based FP8 instructions.
