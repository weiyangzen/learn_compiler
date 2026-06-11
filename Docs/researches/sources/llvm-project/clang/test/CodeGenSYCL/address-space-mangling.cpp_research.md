# Research: sources/llvm-project/clang/test/CodeGenSYCL/address-space-mangling.cpp

Source group: `group-005799-32cd21387a54`
Grouped report: `Docs/researches/groups/group-005799-32cd21387a54_research.md`

## `sources/llvm-project/clang/test/CodeGenSYCL/address-space-mangling.cpp`
- Purpose: Ensures SYCL/OpenCL address spaces participate in function mangling.
- Important symbols/config: four `foo` overloads for `opencl_global`, `opencl_local`, `opencl_private`, and default pointer; `test()` calls each; checks mangled names `PU3AS1i`, `PU3AS3i`, `PU3AS0i`, `Pi`.
- Dependencies/integration/risk: Important for overload disambiguation and ABI stability. Risk is mangling collisions or treating default and explicit private pointers as equivalent.
