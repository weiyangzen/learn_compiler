# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_maxnmp.c

Source group: `group-005149-86bfb01b6662`
Grouped report: `Docs/researches/groups/group-005149-86bfb01b6662_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_maxnmp.c`
- Purpose: codegen test for floating `svmaxnmp` pairwise maximum-number operations on `f16/f32/f64`.
- Important symbols/config: same `-fclang-abi-compat=latest` and overloaded-form coverage; only `_m` and `_x` forms are present.
- Dependencies and lowering: after predicate narrowing, each function calls `llvm.aarch64.sve.fmaxnmp.*`; unlike `svlogb`, there is no explicit inactive vector operand in the checked IR.
- Integration role: verifies ACLE builtin spelling and type routing for the NaN-aware “number” variant of pairwise floating max.
- Risks/study notes: `_m` and `_x` produce the same visible IR signature here, so any semantic difference lives inside intrinsic semantics rather than wrapper lowering.
