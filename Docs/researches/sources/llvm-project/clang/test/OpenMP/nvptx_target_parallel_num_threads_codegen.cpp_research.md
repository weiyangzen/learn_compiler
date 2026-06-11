# Research: sources/llvm-project/clang/test/OpenMP/nvptx_target_parallel_num_threads_codegen.cpp

Source group: `group-005884-a18c01885207`
Grouped report: `Docs/researches/groups/group-005884-a18c01885207_research.md`

## `sources/llvm-project/clang/test/OpenMP/nvptx_target_parallel_num_threads_codegen.cpp`
Purpose: extends `target parallel` codegen coverage to `num_threads`, both constant (`1024`) and runtime (`n`), on NVPTX in CUDA mode.

Important symbols/configuration: `ftemplate`, `bar`, `CHECK1`/`CHECK2`, kernel signatures carrying the captured `n` expression, and `__kmpc_parallel_60` calls whose fourth argument becomes the requested thread count. Integration role: verifies that `num_threads` is propagated through combined-construct lowering into the device runtime call, with correct 32-bit/64-bit ABI handling. Risks/study notes: the checks are mostly about argument plumbing, not enforcement of hardware limits. This is the paired codegen test for the diagnostics-oriented strict-modifier file.
