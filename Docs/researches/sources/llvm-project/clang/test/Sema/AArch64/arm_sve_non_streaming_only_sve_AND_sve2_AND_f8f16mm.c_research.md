# Research: sources/llvm-project/clang/test/Sema/AArch64/arm_sve_non_streaming_only_sve_AND_sve2_AND_f8f16mm.c

Source group: `group-006038-0e31ed199ff7`
Grouped report: `Docs/researches/groups/group-006038-0e31ed199ff7_research.md`

## `sources/llvm-project/clang/test/Sema/AArch64/arm_sve_non_streaming_only_sve_AND_sve2_AND_f8f16mm.c`
- Purpose: guard test for floating-point 8-bit to 16-bit matrix multiply intrinsics requiring `sve`, `sve2`, and `f8f16mm`.
- Key configuration: `%clang_cc1 ... -target-feature +f8f16mm -target-feature +sme -target-feature +sve -target-feature +sve2 -verify=guard`; properties `guard="sve,sve2,f8f16mm"`.
- Important symbols: `svmmla_f16_mf8_fpm` and overloaded `svmmla_fpm`; uses `svmfloat8_t`, `svfloat16_t`, and `fpm_t`.
- Dependencies: requires newer ACLE types such as `svmfloat8_t` and `fpm_t` from `<arm_sve.h>`.
- Integration role: confirms the streaming restriction is preserved even for newer f8/fpm-specific builtins with extra mode/control operands.
- Risks / study notes: only two entry points are covered, but they exercise a less common signature shape with an explicit `fpm_t` parameter.
