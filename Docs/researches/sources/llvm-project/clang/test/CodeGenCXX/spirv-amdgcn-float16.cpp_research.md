# Research: sources/llvm-project/clang/test/CodeGenCXX/spirv-amdgcn-float16.cpp

Source group: `group-005794-ac6c95118eb8`
Grouped report: `Docs/researches/groups/group-005794-ac6c95118eb8_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/spirv-amdgcn-float16.cpp`
Checks `spirv64-amd-amdhsa` lowering of `_Float16` arithmetic to ordinary `half` loads, ops, and stores, with allocas in the default alloca address space and explicit `addrspacecast` to SPIR-V generic-looking `addrspace(4)`. It is a compact backend-facing ABI/addrspace sanity test.
