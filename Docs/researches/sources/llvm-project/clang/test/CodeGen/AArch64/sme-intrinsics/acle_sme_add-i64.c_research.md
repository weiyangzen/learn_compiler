# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sme-intrinsics/acle_sme_add-i64.c

Source group: `group-005113-197c29512b35`
Grouped report: `Docs/researches/groups/group-005113-197c29512b35_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sme-intrinsics/acle_sme_add-i64.c`
- Purpose: same pattern as the 32-bit file, but for 64-bit add-to-ZA operations requiring `+sme2` and `+sme-i16i64`.
- Important symbols/config: tests `svaddha_za64_*` and `svaddva_za64_*`; immediate indices `0` and `7` reflect the narrower 64-bit tile slice space.
- Dependencies/integration: lowers to `llvm.aarch64.sme.addha/addva.nxv2i64`; predicate conversion target is `nxv2i1`.
- Risks/study notes: feature gating matters here; the key comparison with the i32 variant is changed lane count, different legal immediates, and the explicit need for extra SME feature bits.
