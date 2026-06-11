# Research: sources/llvm-project/clang/test/CodeGenSPIRV/Builtins/group.c

Source group: `group-005798-7c9f5022d8ed`
Grouped report: `Docs/researches/groups/group-005798-7c9f5022d8ed_research.md`

## `sources/llvm-project/clang/test/CodeGenSPIRV/Builtins/group.c`
- Purpose: tests no-arg group barrier builtin lowering.
- Key items: `test_group_barrier`, `__builtin_spirv_group_barrier`, check for `@llvm.spv.group.memory.barrier.with.group.sync`.
- Role/risk/study: minimal intrinsic mapping test.
