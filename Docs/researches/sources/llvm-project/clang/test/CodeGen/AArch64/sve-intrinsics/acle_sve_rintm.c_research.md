# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_rintm.c

Source group: `group-005140-992738e4b640`
Grouped report: `Docs/researches/groups/group-005140-992738e4b640_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_rintm.c`
Purpose: tests predicated round-toward-minus-infinity ACLE lowering via `svrintm`.

- Important symbols/config: `_z/_m/_x` forms are all covered for f16/f32/f64 under latest ABI compatibility.
- Dependencies/integration: emits `llvm.aarch64.sve.frintm.*` with converted predicate masks.
- Risks/study notes: because the bodies are trivial, this file is mostly a mapping oracle: ACLE spelling `svrintm_*` must select `frintm`, not a generic rounding intrinsic or wrong inactive-lane mode.
