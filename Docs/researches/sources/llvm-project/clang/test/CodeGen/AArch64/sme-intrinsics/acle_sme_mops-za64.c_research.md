# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sme-intrinsics/acle_sme_mops-za64.c

Source group: `group-005113-197c29512b35`
Grouped report: `Docs/researches/groups/group-005113-197c29512b35_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sme-intrinsics/acle_sme_mops-za64.c`
- Purpose: 64-bit ZA version of the MOPS coverage for S16/U16/F64 and mixed-sign variants.
- Important symbols/config: same overloaded/non-overloaded ACLE macro pattern; requires `+sme2 +sme-f64f64 +sme-i16i64`; tests immediates `0` and `7`.
- Dependencies/integration: lowers to `llvm.aarch64.sme.smops/umops/mops/sumops/usmops` with `nxv8i16` or `nxv2f64` operands.
- Risks/study notes: another feature-sensitive intrinsic binding test; the main study value is seeing the consistent ACLE-to-LLVM naming scheme across ZA32/ZA64 and accumulating/non-accumulating families.
