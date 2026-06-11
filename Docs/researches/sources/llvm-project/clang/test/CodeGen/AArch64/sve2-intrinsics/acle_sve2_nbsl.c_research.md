# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_nbsl.c

Source group: `group-005150-7e2c2641f240`
Grouped report: `Docs/researches/groups/group-005150-7e2c2641f240_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_nbsl.c`
- Purpose: Tests `svnbsl*` ternary bitwise/select-style intrinsics for signed and unsigned element widths, including scalar third-operand forms.
- Important symbols/configuration: Uses the standard overloaded-name macro and SVE2 run matrix; only integer vector types appear.
- Dependencies/integration: All variants lower to `llvm.aarch64.sve.nbsl.*`, with `_n_` forms first splatting the scalar third operand to a vector.
- Risks/study notes: The file does not document semantic truth tables; it documents type-specific lowering. Because one intrinsic family is reused across signed/unsigned widths, this is mostly a frontend type-routing test.
