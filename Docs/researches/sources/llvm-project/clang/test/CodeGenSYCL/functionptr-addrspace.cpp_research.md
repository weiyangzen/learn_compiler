# Research: sources/llvm-project/clang/test/CodeGenSYCL/functionptr-addrspace.cpp

Source group: `group-005799-32cd21387a54`
Grouped report: `Docs/researches/groups/group-005799-32cd21387a54_research.md`

## `sources/llvm-project/clang/test/CodeGenSYCL/functionptr-addrspace.cpp`
- Purpose: Validates function pointer and ordinary pointer parameters in SYCL device code use distinct address-space conventions.
- Important symbols/config: `invoke_function(int (*fptr)(), int *ptr)` expected as `(ptr, ptr addrspace(4))`; lambda passes function pointer via value and local address by generic pointer.
- Dependencies/integration/risk: Useful ABI sanity check for mixed code/data pointers. Risk is wrongly placing function pointers into generic AS4.
