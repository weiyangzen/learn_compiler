# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sme-intrinsics/acle_sme_mopa-za64.c

Source group: `group-005113-197c29512b35`
Grouped report: `Docs/researches/groups/group-005113-197c29512b35_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sme-intrinsics/acle_sme_mopa-za64.c`
- Purpose: 64-bit ZA variant of the MOPA coverage, gated on `+sme2`, `+sme-f64f64`, and `+sme-i16i64`.
- Important symbols/config: tests S16/U16/F64 plus mixed signedness accumulate forms `svsumopa_za64_s16` and `svusmopa_za64_u16`; indices `0` and `7` are used.
- Dependencies/integration: lowers to `llvm.aarch64.sme.{s,u,us,sum}mopa.*` variants with `nxv8i16` or `nxv2f64` vectors and narrowed predicates.
- Risks/study notes: feature gating is central; compare against the ZA32 file to see how supported element kinds shrink and lane counts change with the 64-bit tile shape.
