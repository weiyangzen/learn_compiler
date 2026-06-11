# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_qdmulh.c

Source group: `group-005151-6dbf77f51f7f`
Grouped report: `Docs/researches/groups/group-005151-6dbf77f51f7f_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_qdmulh.c`
- Purpose: verifies signed saturating doubling multiply-high builtin `svqdmulh`.
- Important symbols/configuration: covers plain vector forms, scalar `_n_*` splat forms, and lane forms for `s16/s32/s64`; lane bounds tested are `0/7`, `0/3`, and `0/1`.
- Dependencies/integration: expects direct lowering to `llvm.aarch64.sve.sqdmulh.*` and `.lane.*`; scalar variants exercise Clang’s broadcast construction.
- Risks/study notes: no predication paths exist here, so the test is focused on arithmetic opcode selection and lane-immediate handling rather than mask semantics.
