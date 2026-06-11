# Research: sources/llvm-project/clang/test/CodeGenCXX/amdgpu-kernel-arg-pointer-type.cpp

Source group: `group-005779-f4b4783ba563`
Grouped report: `Docs/researches/groups/group-005779-f4b4783ba563_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/amdgpu-kernel-arg-pointer-type.cpp`
- Purpose: Ensures AMDGPU kernel pointer arguments and by-value aggregates preserve correct pointer/address-space typing without introducing bad `addrspacecast`s.
- Key points: `kernel1`/`kernel2` use plain pointers/references, `kernel3` mixes AS2 and AS1 pointers, `kernel4`/`kernel6` pass structs by indirect alias in `addrspace(4)`, and `kernel7` checks `__restrict` keeps `noalias`. Risks/study notes: this is about ABI typing for kernel entry points, especially where aggregate parameters contain pointers.
