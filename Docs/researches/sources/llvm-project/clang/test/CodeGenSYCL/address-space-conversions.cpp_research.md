# Research: sources/llvm-project/clang/test/CodeGenSYCL/address-space-conversions.cpp

Source group: `group-005799-32cd21387a54`
Grouped report: `Docs/researches/groups/group-005799-32cd21387a54_research.md`

## `sources/llvm-project/clang/test/CodeGenSYCL/address-space-conversions.cpp`
- Purpose: Extensive SYCL SPIR address-space conversion test for pointers/references, casts, overload resolution, and template instantiation identity.
- Important symbols/config: overloads of `bar/foo` on raw vs `opencl_local`; locals in AS1/3/0/5/6; explicit C-style casts; `tmpl(T)` instantiations differentiated by pointee AS in mangling and IR.
- Dependencies/integration/risk: Integrates SYCL frontend address-space deduction with LLVM IR `addrspacecast`. Main risks are wrong overload selection, lost type identity for templates, or invalid null/cast lowering.
