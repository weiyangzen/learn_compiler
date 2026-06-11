# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_extq.c

Source group: `group-005157-7c71fadce08c`
Grouped report: `Docs/researches/groups/group-005157-7c71fadce08c_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_extq.c`
Purpose: checks `svextq_*` extraction/concatenation builtins across integer, floating, `bf16`, and `mfloat8` element types. Important symbols are `ATTR` and 4-part `SVE_ACLE_FUNC`; expected IR is `llvm.aarch64.sve.extq.*` with type-specific lane offsets. Dependencies are `arm_sve.h`, SVE2.1/SME2.1 feature combinations, and C/C++ overloaded forms; integration role is verifying constant-immediate extraction lowering for quad operations across the type surface. Risks: per-type immediate legality, representation of `bf16`/`mf8`, and preserving signed vs unsigned source typing even though IR shapes may coincide. Study note: together with `dupq`, this shows the “quad” style operations introduced around SVE2.1.
