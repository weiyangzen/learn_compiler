# Research: sources/llvm-project/clang/test/SemaCXX/cxx2a-lambda-default-ctor-assign.cpp

Source group: `group-006069-2f5f4099b636`
Grouped report: `Docs/researches/groups/group-006069-2f5f4099b636_research.md`

## `sources/llvm-project/clang/test/SemaCXX/cxx2a-lambda-default-ctor-assign.cpp`
Purpose: checks the C++20 rule that captureless lambdas get defaulted default construction/assignment, while capturing lambdas do not. Important symbols are `no_capture`, `capture_default`, and `explicit_capture` using `decltype(x)` construction/assignment. Integration role is closure special-member synthesis coverage.
