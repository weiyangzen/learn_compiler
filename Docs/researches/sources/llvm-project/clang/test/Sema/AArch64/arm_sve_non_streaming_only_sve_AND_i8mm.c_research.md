# Research: sources/llvm-project/clang/test/Sema/AArch64/arm_sve_non_streaming_only_sve_AND_i8mm.c

Source group: `group-006038-0e31ed199ff7`
Grouped report: `Docs/researches/groups/group-006038-0e31ed199ff7_research.md`

## `sources/llvm-project/clang/test/Sema/AArch64/arm_sve_non_streaming_only_sve_AND_i8mm.c`
- Purpose: verifies non-streaming-only enforcement for integer matrix multiply builtins under `+i8mm`.
- Key configuration: `%clang_cc1 ... -target-feature +i8mm -target-feature +sme -target-feature +sve -verify=guard`; properties `guard="sve,i8mm"`.
- Important symbols: `svmmla`, `svmmla_s32`, `svmmla_u32`, `svusmmla`, `svusmmla_s32`; vector types combine `svint8_t`/`svuint8_t` inputs with `svint32_t`/`svuint32_t` accumulators.
- Integration role: checks signed, unsigned, and mixed signedness entry points all share the same streaming restriction.
- Risks: no semantic differentiation beyond type coverage, so it will not catch wrong-code issues or subtle type selection bugs unless they manifest during semantic checking.
- Study notes: useful for mapping how overloaded names (`svmmla`) coexist with explicitly typed aliases in the SVE ACLE surface.
