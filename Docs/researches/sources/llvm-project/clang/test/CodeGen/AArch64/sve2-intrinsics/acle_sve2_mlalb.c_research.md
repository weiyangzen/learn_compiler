# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_mlalb.c

Source group: `group-005150-7e2c2641f240`
Grouped report: `Docs/researches/groups/group-005150-7e2c2641f240_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_mlalb.c`
- Purpose: CodeGen coverage for `svmlalb*` ACLE intrinsics, checking bottom-half widening multiply-accumulate lowering for signed, unsigned, and FP16->FP32 forms.
- Important symbols/configuration: `SVE_ACLE_FUNC` switches between full-name and overloaded ACLE spellings; `RUN` lines exercise C/C++, overloaded forms, `+sve +sve2`, and `-fclang-abi-compat=latest`; `REQUIRES: aarch64-registered-target`.
- Dependencies/integration: Includes `<arm_sve.h>` and verifies direct lowering to `llvm.aarch64.sve.{smlalb,umlalb,fmlalb}` intrinsics. `_n_` forms prove scalar splat materialization with `insertelement`/`shufflevector`; `_lane_` forms prove immediate lane operands.
- Risks/study notes: Lane coverage is boundary-oriented (`0/7` for half-width sources, `0/3` for 32-bit sources). This file is mainly about front-end builtin selection and LLVM intrinsic naming, not runtime semantics.
