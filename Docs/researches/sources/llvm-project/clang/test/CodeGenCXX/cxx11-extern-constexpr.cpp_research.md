# Research: sources/llvm-project/clang/test/CodeGenCXX/cxx11-extern-constexpr.cpp

Source group: `group-005783-a6722e084f10`
Grouped report: `Docs/researches/groups/group-005783-a6722e084f10_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/cxx11-extern-constexpr.cpp`
Regression for external/static constexpr members across C++11 and C++17, including `available_externally`, `linkonce_odr`, full definitions, POD aggregates, mutable members, and AMDGPU address spaces. Important symbols are `A::Foo`, `CreatePOD::pod`, `Foo::*` members, and internal constexpr globals; the main risk is getting linkage/storage class wrong when a constexpr member becomes ODR-used.
