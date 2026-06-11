# Research: sources/llvm-project/clang/test/OpenMP/nvptx_distribute_parallel_generic_mode_codegen.cpp

Source group: `group-005883-da2082a7ce32`
Grouped report: `Docs/researches/groups/group-005883-da2082a7ce32_research.md`

## `sources/llvm-project/clang/test/OpenMP/nvptx_distribute_parallel_generic_mode_codegen.cpp`
- Purpose: large IR test for `target teams` + `distribute parallel for` in NVPTX generic mode, including `firstprivate`, `lastprivate`, `if(a)`, and pointer-width differences.
- Important symbols/configuration: `main(int argc, char **argv)`, arrays `b/c/d`, global `a`, and helper `foo(int*)`. Two check prefixes cover 64-bit (`CHECK4`) and 32-bit (`CHECK5`) targets.
- Dependencies/integration: heavily exercises OpenMP runtime calls: `__kmpc_target_init`, `__kmpc_distribute_static_init_4`, `__kmpc_parallel_60`, `__kmpc_for_static_init_4`, `__kmpc_alloc_shared`, `__kmpc_free_shared`. The outlined hierarchy models teams-level distribution followed by inner parallel-for execution.
- Risks/study notes: this is highly brittle because it checks exact lowering steps, capture packing, memcpy sizes, and integer widths. Best studied as a reference for how combined distribute/parallel constructs are split between outer team scheduling and inner worker scheduling on NVPTX.
