# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_raddhnt.c

Source group: `group-005153-a7704f76fd21`
Grouped report: `Docs/researches/groups/group-005153-a7704f76fd21_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_raddhnt.c`
- Purpose: tests rounded add-and-narrow-top builtins `svraddhnt*`, including scalar third-operand `_n_` variants.
- Important symbols/config: same macro and `RUN:` matrix as `raddhnb.c`; uses `+sve +sve2`.
- Dependencies and lowering: direct mapping to `llvm.aarch64.sve.raddhnt.*`; scalar last operands are splatted before the call; first operand is the narrow merge/destination vector.
- Integration role: complements `raddhnb.c` by checking the merge-into-top form of the instruction family.
- Risks: argument ordering is the easy place to regress because the first operand is semantically different from the two wide add operands.
- Study notes: compare with `raddhnb`: this file adds a preserved narrow-vector operand, mirroring the `qxtnb` vs `qxtnt` split.
