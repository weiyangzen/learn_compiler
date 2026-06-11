# Research: sources/llvm-project/clang/test/Sema/aarch64-sme2-intrinsics/acle_sme2_imm.cpp

Source group: `group-006044-de2726807dbd`
Grouped report: `Docs/researches/groups/group-006044-de2726807dbd_research.md`

## `sources/llvm-project/clang/test/Sema/aarch64-sme2-intrinsics/acle_sme2_imm.cpp`
- Purpose: negative Sema coverage for SME2 ACLE intrinsics that require immediate operands in tightly bounded ranges.
- Key symbols/config: `RUN` enables `+bf16 +sve +sme +sve2 +sme2` plus subfeatures `+sme-i16i64 +sme-f64f64 +sme-lutv2`; functions use streaming attributes and ZA/ZT state qualifiers like `__arm_in("za")`, `__arm_inout("zt0")`.
- Coverage: tile-range checks for `svread_*`/`svwrite_*`, outer-product intrinsics (`svmopa*`, `svbmopa*`), `svldr_zt`/`svstr_zt`, LUTI lane forms, BF16 lane FMAs, long multiply-add/subtract, vertical dot, `svdot_lane_*`, and ZT write helpers.
- Integration role: validates Clang’s ACLE builtin tables for immediate-range diagnostics across many SME2 families, especially ZA slice selection and lane-index constraints.
- Risks/study notes: highly table-driven and repetitive, so spec or header churn can leave gaps or stale ranges; note the distinct ranges by element width/grouping, and that negative literals diagnose as large unsigned values in some tests elsewhere but here most cases use positive out-of-range constants.
