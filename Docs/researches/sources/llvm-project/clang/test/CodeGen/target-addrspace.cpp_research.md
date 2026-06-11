# Research: sources/llvm-project/clang/test/CodeGen/target-addrspace.cpp

Source group: `group-005775-682b8a5fba0b`
Grouped report: `Docs/researches/groups/group-005775-682b8a5fba0b_research.md`

## `sources/llvm-project/clang/test/CodeGen/target-addrspace.cpp`
Purpose: tests explicit and inferred address-space lowering on NVPTX and AMDGPU. `f`, `p1`, `p2`, `p3`, `t1`, and `t3` cover generic pointers, AS3 pointers, `addrspacecast`, template instantiation on address-space-qualified types, and AMDGPU’s nonzero alloca addrspace. Risk is wrong mangling or loss of target address-space distinctions across calls and returns.
