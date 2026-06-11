# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_rsubhnt.c

Source group: `group-005154-4c4d98dffb90`
Grouped report: `Docs/researches/groups/group-005154-4c4d98dffb90_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_rsubhnt.c`
- Purpose: Tests merge-style rounding subtract-and-narrow top-half intrinsics `svrsubhnt`, with both vector and scalar third operands.
- Important symbols/config: same ACLE overload macro; function signatures include an existing narrow destination `op1` plus widened subtract operands `op2/op3`.
- Lowering details: checks `llvm.aarch64.sve.rsubhnt.*`; scalar `_n_` forms splat the final operand before the intrinsic call; width progression mirrors `s16->i8`, `s32->i16`, `s64->i32` and unsigned equivalents.
- Dependencies/integration role: ensures Clang preserves the merge destination operand in IR and selects the correct “top” narrowing intrinsic rather than the bottom-half form.
- Risks/study notes: this file is mostly structural; it proves operand ordering and splat construction, but not the arithmetic correctness of the merged top-half result.
