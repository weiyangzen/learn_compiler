# Research: sources/llvm-project/clang/test/SemaTemplate/instantiation-default-2.cpp

Source group: `group-006095-e9ada5562426`
Grouped report: `Docs/researches/groups/group-006095-e9ada5562426_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/instantiation-default-2.cpp`
Targets non-type template parameter defaults and argument conversion rules across pre-C++20, C++17, and C++20. `Constant<T, Value>` is instantiated with references, pointers, functions, mismatched function types, and `float` to probe evolving standard rules; dependencies are multiple `RUN` lines with different verify prefixes. Integration role is compatibility coverage for standard-version-dependent NTTP conversion diagnostics; risk is date-sensitive standard wording changes showing up as note churn.
