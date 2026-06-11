# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_ldnt1.c

Source group: `group-005132-a22e4a921f84`
Grouped report: `Docs/researches/groups/group-005132-a22e4a921f84_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_ldnt1.c`
- Purpose: CodeGen test for non-temporal SVE loads `svldnt1*` across integer, floating, `mfloat8_t`, and `bfloat16_t` types, including `vnum` forms and SME streaming-mode compatibility.
- Important symbols/config: `MODE_ATTR` expands to `__arm_streaming` when `__ARM_FEATURE_SME` is defined, so the same wrappers must compile for SVE and SME; `SVE_ACLE_FUNC` again covers overloaded/non-overloaded spellings.
- Dependencies/integration: validates lowering to `llvm.aarch64.sve.ldnt1.*` intrinsics with expected predicate conversion and type-sized GEPs for `vnum`. Extra `RUN` line with `+sme` checks frontend acceptance in streaming contexts.
- Semantics covered: same-width non-temporal loads only, no widening or gather forms; `mfloat8_t` shares the i8-shaped intrinsic path, while `bf16` uses `nxv8bf16`.
- Risks/study notes: test proves intrinsic selection and streaming attribute acceptance, but not cache-behavior semantics of “non-temporal”; the SME hook is the main integration detail that distinguishes this file from the `ldnf1` baseline.
