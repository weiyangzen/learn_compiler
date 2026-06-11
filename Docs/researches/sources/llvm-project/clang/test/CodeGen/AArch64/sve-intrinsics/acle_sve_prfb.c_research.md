# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_prfb.c

Source group: `group-005138-ddccb2729533`
Grouped report: `Docs/researches/groups/group-005138-ddccb2729533_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_prfb.c`
- Purpose: tests byte prefetch intrinsics `svprfb` for immediate policies, `vnum` addressing, and several gather forms.
- Important symbols/config: `SVE_ACLE_FUNC` covers overloaded gather spellings; policy enums are checked as literal `i32` immediates `0..13`; gather tests are excluded under `__ARM_FEATURE_SME`.
- Dependencies/integration: base prefetch uses `llvm.aarch64.sve.prf.nxv16i1.p0`; `vnum` computes a GEP in units of `<vscale x 16 x i8>`; gather variants lower to `prfb.gather.*` intrinsics with either vector bases or scalar base plus vector offsets.
- Risks/study notes: `test_svprfb_gather_u32base_offset` contains an unreachable second `return` after the first one, so the test is intentionally checking only the first lowering path; this file is a good map of how ACLE addressing modes pick different gather intrinsic families.
