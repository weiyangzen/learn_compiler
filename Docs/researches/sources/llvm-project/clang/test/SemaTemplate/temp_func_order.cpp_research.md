# Research: sources/llvm-project/clang/test/SemaTemplate/temp_func_order.cpp

Source group: `group-006096-c10e9f7e65af`
Grouped report: `Docs/researches/groups/group-006096-c10e9f7e65af_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/temp_func_order.cpp`
Purpose: exercises function-template partial ordering through overload resolution. Symbols `f0`..`f6`, template `A`, and conversion operators in `CrazyFun` create cases where pointer/reference patterns or template arguments make one overload more specialized or ambiguous. Risks/study: ambiguous mixed-pointer cases (`f3`, `f5`) and class-template conversion selection.
