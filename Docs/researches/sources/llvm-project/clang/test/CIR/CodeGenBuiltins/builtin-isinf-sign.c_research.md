# Research: sources/llvm-project/clang/test/CIR/CodeGenBuiltins/builtin-isinf-sign.c

Source group: `group-005068-178579f3fa81`
Grouped report: `Docs/researches/groups/group-005068-178579f3fa81_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/builtin-isinf-sign.c`
- Purpose: tests `__builtin_isinf_sign`, which returns `-1`, `0`, or `1` depending on infinity and sign.
- Important symbols: CIR sequence is `cir.is_fp_class fcInf` + `cir.signbit` + nested `cir.select`; LLVM via CIR uses `llvm.is.fpclass.f32` and sign extraction via bitcast-to-`i32`, while OGCG still derives infinity through `fabs == inf`.
- Dependencies/integration/risk/study notes: integration combines classification and sign extraction rather than a single intrinsic; risk is incorrect sign handling for infinities or accidental classification of NaNs/non-infinite values.
