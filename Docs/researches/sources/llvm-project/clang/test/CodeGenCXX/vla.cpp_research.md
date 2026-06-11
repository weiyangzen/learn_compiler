# Research: sources/llvm-project/clang/test/CodeGenCXX/vla.cpp

Source group: `group-005796-cf5e6752faae`
Grouped report: `Docs/researches/groups/group-005796-cf5e6752faae_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/vla.cpp`
Purpose: baseline VLA semantics in C++ across x86_64 and AMDGCN, including template-instantiated bounds, references to VLA typedefs, and range-for over VLAs. `f`, `test0`, `test2`, and `test3` check bound capture timing, address-space-sensitive allocas on AMDGCN, indexed access math, and end-pointer calculation for range iteration. Study note: the tests emphasize that `sizeof` and iteration use the original captured bounds even after the bound variables are reassigned.
