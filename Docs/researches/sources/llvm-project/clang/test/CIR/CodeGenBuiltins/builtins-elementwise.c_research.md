# Research: sources/llvm-project/clang/test/CIR/CodeGenBuiltins/builtins-elementwise.c

Source group: `group-005068-178579f3fa81`
Grouped report: `Docs/researches/groups/group-005068-178579f3fa81_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/builtins-elementwise.c`
- Purpose: large AArch64 test matrix for `__builtin_elementwise_*` math/bit builtins on scalars and vectors.
- Important symbols: unary math (`abs/acos/asin/atan/exp/exp2/log/log2/log10/cos/floor/round/rint/nearbyint/sin/sqrt/tan/trunc`), binary `atan2`, and funnel shifts `fshl/fshr`; CIR maps them to dedicated ops or `cir.call_llvm_intrinsic`, LLVM checks the exact scalar/vector intrinsic names.
- Dependencies/integration/risk/study notes: this file is the main elementwise builtin coverage surface, depending on vector type support and correct overload resolution across scalar/vector integer and FP types; risk is mostly in width/type selection, especially for signed integer `abs` and vector funnel-shift forms.
