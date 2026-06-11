# Research: sources/llvm-project/clang/test/SemaCXX/nullability-declspec.cpp

Source group: `group-006075-0e2045f50a82`
Grouped report: `Docs/researches/groups/group-006075-0e2045f50a82_research.md`

## `sources/llvm-project/clang/test/SemaCXX/nullability-declspec.cpp`
Validates that `_Nullable` / `_Nonnull` applied to the wrong declarator level produce tailored fix-it-style diagnostics for pointers, function pointers, block pointers, member pointers, and member-function pointers. Integration is declarator parsing and nullability attachment rules.
