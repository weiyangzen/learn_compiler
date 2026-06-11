# Research: sources/llvm-project/clang/test/AST/ast-dump-amdgpu-types.c

Source group: `group-005014-167549e6fa97`
Grouped report: `Docs/researches/groups/group-005014-167549e6fa97_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-amdgpu-types.c`
Purpose: validates AMDGPU-specific implicit builtin typedefs for buffer resources and named workgroup barriers. Config requires the AMDGPU registered target and checks both normal AST dumping and PCH deserialization for `__amdgpu_buffer_rsrc_t` and `__amdgpu_named_workgroup_barrier_t`. Integration is target builtin type registration; study note: this is a pure declaration-presence test, not semantic use coverage.
