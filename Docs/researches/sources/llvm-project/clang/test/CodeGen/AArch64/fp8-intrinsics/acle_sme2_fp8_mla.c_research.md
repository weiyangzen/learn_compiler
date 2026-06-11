# Research: sources/llvm-project/clang/test/CodeGen/AArch64/fp8-intrinsics/acle_sme2_fp8_mla.c

Source group: `group-005104-7b850f459fcf`
Grouped report: `Docs/researches/groups/group-005104-7b850f459fcf_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/fp8-intrinsics/acle_sme2_fp8_mla.c`
- Purpose: SME FP8 multiply-accumulate coverage across indexed-lane, single, and multi forms for ZA16 and ZA32 tile groups.
- Important symbols/configuration: macro `SME_ACLE_FUNC` supports overloaded/non-overloaded spellings; wrappers exercise `svmla_lane_*`, `svmla_single_*`, and `svmla_multi_*` with vector-group shapes `vg2x1`, `vg2x2`, `vg2x4`, `vg4x1`, `vg4x2`, `vg4x4`; all functions are `__arm_streaming __arm_inout("za")`.
- Dependencies: `arm_sme.h`, features `+sme +sme-f8f16 +sme-f8f32`, instcombine+tailcallelim; C/C++ and overloaded-form runs.
- Integration role: verifies frontend dispatch to the correct `llvm.aarch64.sme.fp8.fmlal*` / `fmlall*` intrinsic family based on tile precision, grouping, and whether the API is indexed, single-source-group, or multi-source-group.
- Risks/study notes: naming density is high and small suffix changes change backend intrinsics materially; this file is best read as a matrix of source API spelling to backend intrinsic spelling, especially around `.lane`, `.single`, and `.multi` distinctions.
