# Research: sources/llvm-project/clang/test/SemaCXX/primary-base.cpp

Source group: `group-006075-0e2045f50a82`
Grouped report: `Docs/researches/groups/group-006075-0e2045f50a82_research.md`

## `sources/llvm-project/clang/test/SemaCXX/primary-base.cpp`
Itanium ABI layout test: verifies primary-base selection through virtual inheritance yields `sizeof(F) == sizeof(A)`. Classes `A`, `B`, `C`, `F` encode the hierarchy. This is directly ABI-sensitive record-layout coverage.
