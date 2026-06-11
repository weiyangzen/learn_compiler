# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_cmla.c

Source group: `group-005147-bb29560afda3`
Grouped report: `Docs/researches/groups/group-005147-bb29560afda3_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_cmla.c`
Purpose: large regression matrix for complex multiply-accumulate intrinsics `svcmla`, including vector and lane forms over signed and unsigned element types. Important symbols/configuration: covers all quarter-turn rotations, standard `_s*`/`_u*` wrappers, and lane-indexed helpers for 16- and 32-bit types; RUN lines exercise both explicit and overloaded ACLE naming. Dependencies/integration: lowers to `llvm.aarch64.sve.cmla.x.*` and `llvm.aarch64.sve.cmla.lane.x.*`; checks ensure immediate lane and rotation operands land in the expected order. Risks/study notes: because the file is broad and repetitive, it mainly guards TableGen/builtin plumbing, especially the distinction between full-vector and lane forms and correct typing of signed/unsigned entry points.
