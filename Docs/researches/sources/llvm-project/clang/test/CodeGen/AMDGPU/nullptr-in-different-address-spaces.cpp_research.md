# Research: sources/llvm-project/clang/test/CodeGen/AMDGPU/nullptr-in-different-address-spaces.cpp

Source group: `group-005164-ecc560b816fc`
Grouped report: `Docs/researches/groups/group-005164-ecc560b816fc_research.md`

## `sources/llvm-project/clang/test/CodeGen/AMDGPU/nullptr-in-different-address-spaces.cpp`
- Purpose: checks that `nullptr` in ternary expressions with AMDGPU address-space pointers is materialized as a null in the pointee address space, then cast back to generic.
- Important symbols/integration: extern globals `ptr_as3`/`ptr_as5`, functions `get_ptr_as3*` and `get_ptr_as5*`, and IR patterns `addrspacecast (ptr null to ptr addrspace(N))` plus final cast to plain `ptr`. Risk: easy place for incorrect implicit conversions or optimizations to erase address-space-correct nulls.
