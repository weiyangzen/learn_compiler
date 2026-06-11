# Research: sources/llvm-project/clang/test/Sema/aarch64-sve-intrinsics/acle_sve_imm_rotation.cpp

Source group: `group-006044-de2726807dbd`
Grouped report: `Docs/researches/groups/group-006044-de2726807dbd_research.md`

## `sources/llvm-project/clang/test/Sema/aarch64-sve-intrinsics/acle_sve_imm_rotation.cpp`
- Purpose: validates special rotation-constant diagnostics for complex arithmetic intrinsics.
- Key symbols/config: overloaded/non-overloaded ACLE naming support.
- Coverage: `svcadd_*` must use `90` or `270`; `svcmla_*` and `svcmla_lane_*` must use `0`, `90`, `180`, or `270`.
- Integration role: covers non-range immediate validation where only specific discrete constants are legal.
- Risks/study notes: complements generic range tests; useful for studying Clang’s custom semantic checks beyond table min/max bounds.
