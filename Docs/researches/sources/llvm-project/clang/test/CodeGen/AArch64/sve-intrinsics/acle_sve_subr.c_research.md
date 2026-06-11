# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_subr.c

Source group: `group-005143-727bbe61babf`
Grouped report: `Docs/researches/groups/group-005143-727bbe61babf_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_subr.c`
- Purpose: mirrors `acle_sve_sub.c` but for reverse subtraction `svsubr*`, validating operand reversal in lowered IR.
- Important symbols/config: same `MODE_ATTR` and `SVE_ACLE_FUNC` scaffolding; same SVE/SME and overloaded-form `RUN` matrix.
- Dependencies: `arm_sve.h`; LLVM intrinsics `llvm.aarch64.sve.subr*`, `fsubr*`, plus `.u` variants used for `_x` forms and standard `convert.from.svbool.*` helpers.
- Integration role: confirms Clang preserves reverse-subtract semantics in all ACLE entrypoints, including vector-vector and vector-scalar-broadcast forms, rather than reusing plain subtract with wrong operand order.
- Risks: operand-order regressions are the main failure mode; `_x` checks are especially sensitive because they verify reversal by expecting `sub.u(... op2, op1)` or scalar-splat first. Lane-inactive semantics are still not runtime-tested here.
- Study notes: `_z` forms still zero inactive lanes before the operation; `_m` keeps passthrough semantics; `_x` lowers to unordered `.u` intrinsics with reversed operands. Scalar `_n_` tests are useful for spotting exactly where broadcast happens relative to operand reversal.
