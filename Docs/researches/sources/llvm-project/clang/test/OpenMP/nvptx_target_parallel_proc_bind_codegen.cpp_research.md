# Research: sources/llvm-project/clang/test/OpenMP/nvptx_target_parallel_proc_bind_codegen.cpp

Source group: `group-005884-a18c01885207`
Grouped report: `Docs/researches/groups/group-005884-a18c01885207_research.md`

## `sources/llvm-project/clang/test/OpenMP/nvptx_target_parallel_proc_bind_codegen.cpp`
Purpose: codegen test for `target parallel proc_bind(...)` on NVPTX, across OpenMP 4.5 and default mode, checking that all variants still lower as device parallel regions.

Important symbols/configuration: `proc_bind(master)`, `proc_bind(spread)`, `proc_bind(close)` inside `ftemplate`; check sets `CHECK45-*` and `CHECK-*` for 64-bit, 32-bit, and 32-bit-with-exceptions compiles. The IR shows scalar captures being bitcast through integer slots and then passed to `__kmpc_parallel_60`. Integration role: regression coverage that `proc_bind` does not change the basic execution-mode lowering for these GPU target-parallel constructs. Risks/study notes: despite the comment about SPMD mode, the visible assertions mainly lock down kernel signatures and `__kmpc_parallel_60` calls, not an explicit execution-mode flag. Good file for comparing OpenMP-version-conditioned expectations and ABI-width differences.
