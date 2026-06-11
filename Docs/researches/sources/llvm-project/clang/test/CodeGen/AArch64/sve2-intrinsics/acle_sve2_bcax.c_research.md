# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_bcax.c

Source group: `group-005146-4ecf596bdee1`
Grouped report: `Docs/researches/groups/group-005146-4ecf596bdee1_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_bcax.c`
- Purpose: Verifies bit clear and XOR intrinsic `svbcax*` for signed/unsigned vectors and scalar `_n_` third operands.
- Important symbols/config: Full width matrix `8/16/32/64`; `_n_` variants splat `op3`. FileCheck expects `llvm.aarch64.sve.bcax.*`.
- Dependencies/integration/risks/study notes: Integration role is generic bitwise intrinsic lowering with both signed and unsigned ACLE spellings mapping to the same underlying integer-vector opcode family. Good study file for seeing ACLE signedness as a type-system distinction rather than opcode distinction.
