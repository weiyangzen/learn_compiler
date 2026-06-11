# Research: sources/llvm-project/clang/test/CodeGenCXX/ptrauth-explicit-vtable-pointer-control.cpp

Source group: `group-005793-3b0d54551f78`
Grouped report: `Docs/researches/groups/group-005793-3b0d54551f78_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/ptrauth-explicit-vtable-pointer-control.cpp`
Major C++20 feature test for `ptrauth_cxx_vtable_pointer(...)` attributes overriding default/type/address/custom discrimination, including consteval initialization and inheritance cases. It checks both constant initializers and call-site authentication formulas; risk is merging explicit annotations with global ptrauth flags.
