# Research: sources/llvm-project/clang/test/CodeGenSPIRV/Builtins/ids_and_ranges.c

Source group: `group-005798-7c9f5022d8ed`
Grouped report: `Docs/researches/groups/group-005798-7c9f5022d8ed_research.md`

## `sources/llvm-project/clang/test/CodeGenSPIRV/Builtins/ids_and_ranges.c`
- Purpose: builtin mapping coverage for SPIR-V workgroup/global/subgroup query functions across 32-bit and 64-bit targets.
- Key items: `test_num_workgroups`, `test_workgroup_size/id`, `test_local/global_invocation_id`, `test_global_size/offset`, `test_subgroup_*`; checks width-specific intrinsic variants.
- Role/risk/study: key detail is width selection from target pointer size for many queries, while subgroup queries stay i32.
