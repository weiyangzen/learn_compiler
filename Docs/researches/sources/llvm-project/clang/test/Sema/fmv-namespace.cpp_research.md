# Research: sources/llvm-project/clang/test/Sema/fmv-namespace.cpp

Source group: `group-006053-011995a268a7`
Grouped report: `Docs/researches/groups/group-006053-011995a268a7_research.md`

## `sources/llvm-project/clang/test/Sema/fmv-namespace.cpp`
No-diagnostics AArch64 test for function multiversioning inside a namespace. `Name::foo` has `target_version("default")` and `target_version("sve")`, and `bar` calls the resolved overload set. ABI/tooling relevance is symbol grouping and FMV eligibility in namespace scope.
