# Research: sources/llvm-project/clang/test/SemaCXX/cxx1z-noexcept-function-type.cpp

Source group: `group-006069-2f5f4099b636`
Grouped report: `Docs/researches/groups/group-006069-2f5f4099b636_research.md`

## `sources/llvm-project/clang/test/SemaCXX/cxx1z-noexcept-function-type.cpp`
Purpose: validates the C++17 change that exception specifications participate in function type, plus compatibility warnings in older modes. Important coverage includes redeclarations, function pointer assignment/deduction, dependent exception specs, ABI-compat mangling warnings, operator new/delete selection, and SFINAE on `throw(...)` / `noexcept(...)`. Integration role is type system + mangling + overload resolution coverage; study the `CompatWarning` and `OperatorDelete` namespaces for ABI and semantic consequences.
