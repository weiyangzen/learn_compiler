# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_cmpuo.c

Source group: `group-005126-1aaea425d8f6`
Grouped report: `Docs/researches/groups/group-005126-1aaea425d8f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_cmpuo.c`
- Purpose: CodeGen coverage for floating-point unordered-compare ACLE intrinsics `svcmpuo_*` over `f16/f32/f64`, including scalar-second-operand `_n_` forms; verifies both C and C++ entry points and overloaded/non-overloaded naming.
- Important symbols/config: `MODE_ATTR` switches to `__arm_streaming` under SME; `SVE_ACLE_FUNC` abstracts overloaded vs full names; `RUN` lines require `+sve`, also compile under `+sme`, and check IR after `mem2reg,tailcallelim`.
- Integration, dependencies, risks, study notes: depends on `<arm_sve.h>` and LLVM intrinsics `llvm.aarch64.sve.fcmpuo.*` plus `convert.from/to.svbool`; scalar `_n_` cases explicitly splat the scalar with `insertelement`/`shufflevector`; main risk is predicate-width conversion drift by element size and wrong scalar-splat lowering for `float16_t`.
