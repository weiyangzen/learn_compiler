# Research: sources/llvm-project/clang/test/CIR/CodeGenBuiltins/builtin-isfpclass.c

Source group: `group-005068-178579f3fa81`
Grouped report: `Docs/researches/groups/group-005068-178579f3fa81_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/builtin-isfpclass.c`
- Purpose: direct tests for `__builtin_isinf`, `isfinite`, `isnormal`, `issubnormal`, `iszero`, `issignaling`, and generic `__builtin_isfpclass`.
- Important symbols: CIR’s `cir.is_fp_class` categories (`fcInf`, `fcFinite`, `fcNormal`, `fcSubnormal`, `fcZero`, `fcSNan`, `fcNan`) and the corresponding numeric masks passed to `llvm.is.fpclass.*`; includes half, float, double, long double, and `_Float16`.
- Dependencies/integration/risk/study notes: integration relies on correct category-to-mask mapping and type-specific intrinsic selection; the commented-out strict-FENV and vector cases show current unsupported/unfinished surface area.
