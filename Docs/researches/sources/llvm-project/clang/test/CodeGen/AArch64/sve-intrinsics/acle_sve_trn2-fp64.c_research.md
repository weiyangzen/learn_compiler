# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_trn2-fp64.c

Source group: `group-005143-727bbe61babf`
Grouped report: `Docs/researches/groups/group-005143-727bbe61babf_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_trn2-fp64.c`
- Purpose: companion to `trn1-fp64.c`, validating `svtrn2q` lowering under `+f64mm`.
- Important symbols/config: same `+f64mm` gating and overloaded/non-overloaded coverage; functions call `svtrn2q_*`.
- Dependencies: `arm_sve.h`; LLVM intrinsics `llvm.aarch64.sve.trn2q.*`.
- Integration role: ensures Clang maps second-half transpose `q` intrinsics to the right LLVM entrypoints for each supported type.
- Risks: like the `trn1q` file, this only proves success cases with the feature present. The overlap between plain `trn2` and `trn2q` APIs makes the test important for feature-conditioned builtin selection.
- Study notes: structure is intentionally parallel to `trn1-fp64.c`; the main thing to watch is intrinsic family name `trn2q` rather than operand typing.
