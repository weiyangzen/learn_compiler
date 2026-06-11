# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_subhnt.c

Source group: `group-005155-4f7ab8872fa1`
Grouped report: `Docs/researches/groups/group-005155-4f7ab8872fa1_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_subhnt.c`
- Purpose: Companion to `subhnb.c`, testing top-half merge form `svsubhnt` with both vector and scalar third operands.
- Important symbols/config: IR takes an existing narrow destination vector plus two wide operands; `_n_` forms scalar-splat the third operand before calling `llvm.aarch64.sve.subhnt.*`.
- Dependencies: `arm_sve.h`, SVE2 target, LLVM `subhnt` intrinsics, `FileCheck`.
- Integration role: Ensures Clang preserves the extra merge operand needed to fill the top half of the destination vector.
- Risks: Structural checks only; they prove operand ordering and intrinsic name, not the exact lane placement semantics.
- Study notes: The signature shape matches `shrnt.c`: destination narrow vector first, then wide sources.
