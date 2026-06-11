# Research: sources/llvm-project/clang/test/CodeGen/AArch64/fpm-helpers.c

Source group: `group-005106-2229b1e8f664`
Grouped report: `Docs/researches/groups/group-005106-2229b1e8f664_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/fpm-helpers.c`
- Purpose: codegen test for AArch64 floating-point mode helper builtins, checking that Clang folds helper calls to constant `i64` results/ranges in LLVM IR for C and C++.
- Important symbols/configuration: `fpm_t`; `__arm_fpm_init`; setters such as `__arm_set_fpm_src1_format`, `__arm_set_fpm_src2_format`, `__arm_set_fpm_dst_format`, overflow setters, and `__arm_set_fpm_{lscale,lscale2,nscale}`; enum-like arguments `__ARM_FPM_E5M2`, `__ARM_FPM_E4M3`, `__ARM_FPM_INFNAN`, `__ARM_FPM_SATURATE`; macros `INIT_ZERO` and `INIT_ONES`.
- Dependencies: conditionally includes `arm_neon.h`, `arm_sve.h`, or `arm_sme.h`; requires `aarch64-registered-target`; verified with `%clang_cc1 -O2 -emit-llvm` and `FileCheck`.
- Integration role: validates frontend builtin definitions shared across multiple Arm headers and ensures backend-independent IR shape/range metadata stays stable across Neon/SVE/SME header entry points.
- Risks: brittle against any change in builtin bit-layout, enum values, return type ranges, or constant-folding strategy; checks exact constants like `-8`, `64`, `16384`, `8323072`.
- Study notes: the test is mostly about immediate encoding semantics, not runtime behavior. The `range(...)` annotations in the checks are as important as the returned constants because they verify IR attributes derived from known bitfields.
