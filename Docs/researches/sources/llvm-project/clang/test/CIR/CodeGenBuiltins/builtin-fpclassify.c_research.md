# Research: sources/llvm-project/clang/test/CIR/CodeGenBuiltins/builtin-fpclassify.c

Source group: `group-005068-178579f3fa81`
Grouped report: `Docs/researches/groups/group-005068-178579f3fa81_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/builtin-fpclassify.c`
- Purpose: validates `__builtin_fpclassify` lowering on float inputs into a staged classification decision tree.
- Important symbols: macros `FP_NAN`, `FP_INFINITE`, `FP_ZERO`, `FP_SUBNORMAL`, `FP_NORMAL`; CIR uses repeated `cir.is_fp_class` plus nested ternaries/selects, LLVM via CIR uses `llvm.is.fpclass.f32`, and OGCG shows its older manual decomposition via `fcmp`, `fabs`, and thresholds.
- Dependencies/integration/risk/study notes: this is both semantic coverage and a parity check showing CIR’s more direct use of fpclass intrinsics; risk lies in preserving classification priority order and mask constants, especially distinguishing normal vs subnormal after ruling out zero/nan/inf.
