# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_minnmp.c

Source group: `group-005149-86bfb01b6662`
Grouped report: `Docs/researches/groups/group-005149-86bfb01b6662_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_minnmp.c`
- Purpose: floating pairwise minimum-number (`svminnmp`) coverage for `f16/f32/f64`, `_m` and `_x`.
- Important symbols/config: identical scaffold to `maxnmp`, including `-fclang-abi-compat=latest` and overloaded-form runs.
- Dependencies and lowering: each wrapper narrows `svbool_t` and calls `llvm.aarch64.sve.fminnmp.*`.
- Integration role: confirms the minimum-number ACLE builtins hit the correct intrinsic family for all supported floating widths shown here.
- Risks/study notes: same caveat as `maxnmp`: `_m` vs `_x` is not distinguished by extra IR operands in this checked output.
