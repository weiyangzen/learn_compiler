# Research: sources/llvm-project/clang/test/SemaCXX/warn-unsequenced-paren-list-init.cpp

Source group: `group-006085-b95e6bbab439`
Grouped report: `Docs/researches/groups/group-006085-b95e6bbab439_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-unsequenced-paren-list-init.cpp`
Small C++20 sequencing test for parenthesized aggregate and array initialization. `agg1/arr1` show well-ordered cases; `agg2/arr2` prove modification-plus-access in initializer elements still triggers `-Wunsequenced`.
