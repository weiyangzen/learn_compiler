# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_get2.c

Source group: `group-005129-b4a01260b88d`
Grouped report: `Docs/researches/groups/group-005129-b4a01260b88d_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_get2.c`
- Purpose: Tests tuple-element extraction for 2-way SVE tuple types (`svget2_*`) across integer, float, `mfloat8`, and `bfloat16`.
- Important symbols/config: `ATTR` maps to `__arm_streaming` under SME; overloaded/non-overloaded macro handling; RUN lines cover `+sve`, `+sme`, and combined `+sve +sme`.
- Dependencies: `<arm_sve.h>`; no target intrinsic calls here, only aggregate reconstruction with LLVM `insertvalue`/`extractvalue`.
- Integration role: Verifies ABI lowering for tuple arguments and constant-index extraction semantics from frontend-built aggregate values.
- Risks: These checks depend on Clang’s ABI coercion strategy for tuple structs. Frontend ABI refactors could change the IR while preserving source semantics.
- Study notes: The file shows that tuple extraction is modeled as aggregate manipulation rather than a dedicated backend intrinsic.
