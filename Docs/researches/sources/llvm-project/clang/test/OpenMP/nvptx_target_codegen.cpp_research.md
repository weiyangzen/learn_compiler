# Research: sources/llvm-project/clang/test/OpenMP/nvptx_target_codegen.cpp

Source group: `group-005884-a18c01885207`
Grouped report: `Docs/researches/groups/group-005884-a18c01885207_research.md`

## `sources/llvm-project/clang/test/OpenMP/nvptx_target_codegen.cpp`
Purpose: broad NVPTX target-region codegen regression covering empty targets, `if` conditions, scalar/array/VLA/struct captures, member functions, nested `parallel`, pointer mapping, noreturn calls, and 32-bit vs 64-bit ABI differences.

Important symbols/configuration: global `__thread int id;`, `TT`, `S1`, `targetBar`, `foo`, `ftemplate`, `fstatic`, `baz`, `unreachable_call`; `CHECK1`/`CHECK2`; runtime calls like `__kmpc_target_init/deinit`, `__kmpc_parallel_60`, `__kmpc_alloc_shared/free_shared`. The checks pin down generated kernel signatures, VLA extents, struct field access, member-call lowering, and `unreachable` after `assert(0)`. Integration role: this is the central contract test for OpenMP target lowering on NVPTX. Risks/study notes: it is very high-maintenance because small IR refactors can break it; especially useful for studying how Clang passes mapped aggregates/VLAs into kernels and how nested parallel regions within device code are outlined.
