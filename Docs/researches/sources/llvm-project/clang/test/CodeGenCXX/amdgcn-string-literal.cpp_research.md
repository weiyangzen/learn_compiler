# Research: sources/llvm-project/clang/test/CodeGenCXX/amdgcn-string-literal.cpp

Source group: `group-005779-f4b4783ba563`
Grouped report: `Docs/researches/groups/group-005779-f4b4783ba563_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/amdgcn-string-literal.cpp`
- Purpose: Tests AMDGCN address-space placement of string literals, global character arrays, and local array copies.
- Key points: string literals live in `addrspace(4)` constants; `g_str` is a global pointer in `addrspace(1)` initialized via `addrspacecast`; `g_array` is a mutable global array in `addrspace(1)`; local array initialization uses `llvm.memcpy` from a private constant. Study note: good snapshot of how AMDGPU distinguishes read-only literal storage from ordinary global arrays.
