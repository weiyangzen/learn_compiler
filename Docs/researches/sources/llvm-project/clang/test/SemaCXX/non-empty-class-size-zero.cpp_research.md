# Research: sources/llvm-project/clang/test/SemaCXX/non-empty-class-size-zero.cpp

Source group: `group-006075-0e2045f50a82`
Grouped report: `Docs/researches/groups/group-006075-0e2045f50a82_research.md`

## `sources/llvm-project/clang/test/SemaCXX/non-empty-class-size-zero.cpp`
ABI/layout regression: confirms a non-empty class containing multiple zero-length arrays still yields the expected containing-struct size on Apple x86_64 Darwin. `sizeof(Y) == 8` is the key invariant. Integration is record layout; highly ABI-sensitive.
