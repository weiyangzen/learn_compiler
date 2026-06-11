# Research: sources/llvm-project/clang/test/Driver/visibility.cpp

Source group: `group-005820-c027e19d7699`
Grouped report: `Docs/researches/groups/group-005820-c027e19d7699_research.md`

## `sources/llvm-project/clang/test/Driver/visibility.cpp`
Covers interaction between `-fvisibility=` and `-fvisibility-ms-compat`, especially implicit `-ftype-visibility=default` when MS compatibility is active. The key risk is emitting inconsistent symbol/type visibility combinations.
