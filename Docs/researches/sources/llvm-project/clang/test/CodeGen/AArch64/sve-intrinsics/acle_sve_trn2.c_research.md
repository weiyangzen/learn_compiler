# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_trn2.c

Source group: `group-005143-727bbe61babf`
Grouped report: `Docs/researches/groups/group-005143-727bbe61babf_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_trn2.c`
- Purpose: baseline `svtrn2` CodeGen tests for integer, float, predicate, and bf16 types.
- Important symbols/config: same macro and SME-aware setup as `trn1.c`; bool forms again bypass the macro and use explicit `svtrn2_b*` names.
- Dependencies: `arm_sve.h`; LLVM intrinsics `llvm.aarch64.sve.trn2.*`, predicate-specific `trn2.b16/.b32/.b64`, and `nxv16i1` for `b8`.
- Integration role: checks the second-half transpose APIs lower distinctly from `trn1` while preserving the same per-type selection rules.
- Risks: the predicate cases are again the sharp edge because the intrinsic family differs by boolean granularity. This file verifies exact IR shape only, not vector permutation semantics at execution time.
- Study notes: best read side-by-side with `trn1.c`; differences are almost entirely in the intrinsic name (`trn2`) and expected permutation half.
