# Research: sources/llvm-project/clang/test/SemaCXX/issue547.cpp

Source group: `group-006073-b0c1ccc398ae`
Grouped report: `Docs/researches/groups/group-006073-b0c1ccc398ae_research.md`

## `sources/llvm-project/clang/test/SemaCXX/issue547.cpp`
Purpose: acceptance test for partial specializations that classify function types by cv/ref qualifiers and variadicness. Symbols/config: primary `classify_function`, many specializations, typedefs `f0`-`f3`, and `check0`-`check3` arrays. Dependencies/integration: template pattern matching over function types only. Risks/study: handy reference for how function type qualifiers appear in template specialization patterns.
