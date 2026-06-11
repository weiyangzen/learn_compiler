# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_luti.c

Source group: `group-005149-86bfb01b6662`
Grouped report: `Docs/researches/groups/group-005149-86bfb01b6662_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_luti.c`
- Purpose: exercises LUTI intrinsics (`svluti2_lane`, `svluti4_lane`, and `svluti4_lane_*_x2`) across SVE/SME modes and several element types.
- Important symbols/config: `RUN` lines are richer than the other files, using `-fclang-abi-compat=latest`, `+lut`, both `+sve/+sve2` and `+sme/+sme2`, plus a compile-only diagnostic run; `MODE_ATTR` becomes `__arm_streaming` under `__ARM_FEATURE_SME`; `SVE_ACLE_FUNC` is a 2-argument concatenation macro here.
- Dependencies and lowering: depends on `<arm_sve.h>` and dual check prefixes (`SME-CHECK` and regular `CHECK`); SME paths call `llvm.aarch64.sve.luti2`/`luti4`/`luti4.x2`, while non-SME SVE paths call `.lane` or `.lane.x2` variants. The `x2` tests also expose ABI lowering of tuple types, with SME extracting halves via `llvm.vector.extract`.
- Integration role: this is a cross-mode ABI/codegen test, confirming that the same ACLE surface API maps to different IR entry points depending on streaming-SME availability.
- Risks/study notes: lane immediates are central and visibly differ between SME and non-SME checks for some cases; the tuple (`x2`) lowering is the most ABI-sensitive part of the file.
