# Research: sources/llvm-project/clang/test/SemaCXX/new-delete-array.cpp

Source group: `group-006074-511779539651`
Grouped report: `Docs/researches/groups/group-006074-511779539651_research.md`

## `sources/llvm-project/clang/test/SemaCXX/new-delete-array.cpp`
- `Purpose / integration`: Regression for deduced class template specializations in array `new`.
- `Key points`: `auto p = new A[]{};` diagnoses differently in C++14 (`A` needs template args) vs C++17 (`cannot form array of deduced class template specialization type`). Small standard-version behavior pin.
