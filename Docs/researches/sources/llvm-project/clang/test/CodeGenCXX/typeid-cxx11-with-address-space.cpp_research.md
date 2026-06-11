# Research: sources/llvm-project/clang/test/CodeGenCXX/typeid-cxx11-with-address-space.cpp

Source group: `group-005796-cf5e6752faae`
Grouped report: `Docs/researches/groups/group-005796-cf5e6752faae_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/typeid-cxx11-with-address-space.cpp`
Purpose: ensure `constexpr` `typeid` references in C++11 constants are emitted correctly on GPU-like targets with nontrivial address spaces. `Item`, `make_impl`, `item`, `items`, `x`, and `y` test that typeinfo pointers get `addrspacecast` from RTTI globals in addrspace(1), and addrspace(4) when the default address space is nonzero. Dependency is `<typeinfo>`; risk is constant-evaluation or ABI breakage when address-space-qualified pointers flow through constexpr aggregates.
