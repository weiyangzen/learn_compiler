# Research: sources/llvm-project/clang/test/CodeGen/flt_eval_macro.cpp

Source group: `group-005766-8fbf96395fc4`
Grouped report: `Docs/researches/groups/group-005766-8fbf96395fc4_research.md`

## `sources/llvm-project/clang/test/CodeGen/flt_eval_macro.cpp`
Purpose: tests `__FLT_EVAL_METHOD__` and actual arithmetic widening under `source`, `double`, and `extended` evaluation modes, including target defaults like AIX PPC. Symbols `getFEM` and `func`; risk is mismatch between macro value and emitted arithmetic precision/truncation.
