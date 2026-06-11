# Research: sources/llvm-project/clang/test/CodeGen/amdgpu-image-rsrc-type-debug-info.c

Source group: `group-005738-50db1d154e67`
Grouped report: `Docs/researches/groups/group-005738-50db1d154e67_research.md`

## `sources/llvm-project/clang/test/CodeGen/amdgpu-image-rsrc-type-debug-info.c`
Purpose: checks debug info for an AMDGPU image-resource local variable allocated in private address space. Important symbols/config: `__amdgpu_texture_t img`, private `alloca <8 x i32> ... addrspace(5)`, `addrspacecast`, and `#dbg_declare` with a `DW_OP_xderef` expression; integration is debug-info emission for special target resource types. Risks/study notes: debug metadata for non-default address spaces is easy to get wrong even when codegen itself is correct.
