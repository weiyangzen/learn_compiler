# Research: sources/llvm-project/clang/test/SemaCXX/no-warn-unused-const-variables.cpp

Source group: `group-006075-0e2045f50a82`
Grouped report: `Docs/researches/groups/group-006075-0e2045f50a82_research.md`

## `sources/llvm-project/clang/test/SemaCXX/no-warn-unused-const-variables.cpp`
Checks `-Wno-unused-const-variable` only suppresses the internal-linkage `const int j`, while ordinary unused variable `i` still warns. Purpose is warning-option selectivity. Risk is low and tied to warning grouping.
