# Research: sources/llvm-project/clang/test/SemaTemplate/temp_class_order.cpp

Source group: `group-006096-c10e9f7e65af`
Grouped report: `Docs/researches/groups/group-006096-c10e9f7e65af_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/temp_class_order.cpp`
Purpose: checks partial-specialization ordering and ambiguity resolution for class templates. `X1` encodes increasingly specialized pointer forms; `X2` creates overlapping partials to force ambiguity notes. Integration role is a narrow Sema regression for specialization ordering; study the array-size assertions and the ambiguous `X2<int*, int*>` case.
