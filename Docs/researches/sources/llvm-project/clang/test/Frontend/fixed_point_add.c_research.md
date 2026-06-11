# Research: sources/llvm-project/clang/test/Frontend/fixed_point_add.c

Source group: `group-005823-282577b468ae`
Grouped report: `Docs/researches/groups/group-005823-282577b468ae_research.md`

## `sources/llvm-project/clang/test/Frontend/fixed_point_add.c`
- Purpose: IR regression test for fixed-point `+` across signed/unsigned `_Accum`/`_Fract`, integer/bool mixing, and saturated destinations.
- Important symbols: global operands (`sa`, `a`, `usa`, `sf`, `uf`, `sa_sat`, `usa_sat`, `uf_sat`, `i`, `ui`, `b`) plus many tiny functions named by operand/result shape like `sadd_sasaf`, `int_aab`, `sat_usasusasi`.
- Dependencies/config: two `clang_cc1` modes, plain `-ffixed-point` and `-fpadding-on-unsigned-fixed-point`; checked with `FileCheck` under `SIGNED` vs `UNSIGNED` prefixes. Saturating paths depend on LLVM intrinsics such as `llvm.sadd.sat.*` and `llvm.uadd.sat.*`.
- Integration role: exercises Clang’s common-type selection, sign/zero extension, scale alignment via shifts, truncation/downscaling, and special handling for padded unsigned fixed-point layouts.
- Risks: many expectations hinge on exact temporary widths (`i17`, `i39`, `i41`, etc.) and chosen arithmetic right/left shifts; backend or semantic refactors can break tests by changing legalization strategy even if language semantics stay valid.
- Study notes: compare `sa + usa`, `usa + i`, and saturated unsigned cases to see how padding changes both the arithmetic width and whether signed or unsigned saturation intrinsics are selected.
