# Research: sources/llvm-project/clang/test/Sema/AArch64/arm_sve_non_streaming_only_sve_AND_sve-f16f32mm.c

Source group: `group-006038-0e31ed199ff7`
Grouped report: `Docs/researches/groups/group-006038-0e31ed199ff7_research.md`

## `sources/llvm-project/clang/test/Sema/AArch64/arm_sve_non_streaming_only_sve_AND_sve-f16f32mm.c`
- Purpose: Sema check for half-precision input / single-precision accumulate matrix multiply intrinsics behind `+sve-f16f32mm`.
- Key configuration: `%clang_cc1 ... -target-feature +sme -target-feature +sve -target-feature +sve-f16f32mm -verify=guard`; properties `guard="sve,sve-f16f32mm"`.
- Important symbols: `svmmla` and `svmmla_f32_f16` with `svfloat16_t` inputs and `svfloat32_t` accumulator/result.
- Integration role: validates both overloaded and explicit-name variants share the same non-streaming builtin annotation.
- Risks: limited to attribute diagnostics; does not inspect feature interactions beyond the required target-feature set.
- Study notes: concise example of cross-type accumulator intrinsics in ACLE naming.
