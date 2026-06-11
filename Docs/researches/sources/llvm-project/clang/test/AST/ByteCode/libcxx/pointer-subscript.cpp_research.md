# Research: sources/llvm-project/clang/test/AST/ByteCode/libcxx/pointer-subscript.cpp

Source group: `group-005012-7bdeffaf028c`
Grouped report: `Docs/researches/groups/group-005012-7bdeffaf028c_research.md`

## `sources/llvm-project/clang/test/AST/ByteCode/libcxx/pointer-subscript.cpp`
No-diagnostics regression for pointer subscripting through a simplified `std::unique_ptr<T[]>`. `WithTrivialDtor`, `operator==`, and `(void)(p[1] == WithTrivialDtor())` exercise array-element access from a wrapped raw pointer in constexpr, relevant to container-like library code.
