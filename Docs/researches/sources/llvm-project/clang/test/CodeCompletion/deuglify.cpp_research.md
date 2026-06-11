# Research: sources/llvm-project/clang/test/CodeCompletion/deuglify.cpp

Source group: `group-005101-b4af24102200`
Grouped report: `Docs/researches/groups/group-005101-b4af24102200_research.md`

## `sources/llvm-project/clang/test/CodeCompletion/deuglify.cpp`
Regression for “deuglifying” standard-library-like identifiers in completion rendering. Template parameters like `_Tp` and `__index` should display as `Tp`/`index` in user-facing signatures, while truly user-visible ugly members like `__stays_ugly` remain unchanged.
