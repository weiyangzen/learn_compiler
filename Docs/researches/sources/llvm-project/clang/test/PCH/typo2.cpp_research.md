# Research: sources/llvm-project/clang/test/PCH/typo2.cpp

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/PCH/typo2.cpp`
Purpose: smaller typo-correction regression where a struct declaration `Test` exists in the PCH and the use phase refers to `::Yest`. The expected suggestion proves typo correction still consults PCH-loaded types. Risk is incomplete typo candidate indexing.
