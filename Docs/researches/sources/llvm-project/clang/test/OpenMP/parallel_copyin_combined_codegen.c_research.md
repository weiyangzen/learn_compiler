# Research: sources/llvm-project/clang/test/OpenMP/parallel_copyin_combined_codegen.c

Source group: `group-005894-1ab10b6c8690`
Grouped report: `Docs/researches/groups/group-005894-1ab10b6c8690_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_copyin_combined_codegen.c`
Purpose: LLVM IR codegen test for `copyin` on combined `parallel` forms in C. It checks that a `threadprivate` global (`x`) is copied from the master thread into worker thread-local storage before loop/sections/master bodies execute.

Important symbols/configuration:
- `#pragma omp threadprivate(x)` is the core precondition.
- Test entry points: `test_omp_parallel_copyin`, `test_omp_parallel_for_copyin`, `test_omp_parallel_for_simd_copyin`, `test_omp_parallel_sections_copyin`, `test_omp_parallel_master_copyin`.
- `RUN` uses `%clang_cc1 -fopenmp -emit-llvm` on `x86_64-unknown-linux`; `FileCheck` matches exact IR structure.
- Key runtime/IR hooks: `llvm.threadlocal.address.p0`, `__kmpc_fork_call`, `__kmpc_barrier`, `__kmpc_for_static_init_4`, `__kmpc_for_static_fini`, `__kmpc_master`, `__kmpc_end_master`.

Dependencies/integration role:
- Exercises Clang OpenMP lowering against the libomp runtime ABI.
- Verifies the outlined-function calling convention: original TLS address passed into outlined regions, compared against worker TLS address, then copied if different.
- Confirms construct-specific follow-up lowering: static loop scheduling, sections lowering via `switch`, SIMD metadata via `!llvm.access.group`, and `parallel master` master-only execution.

Risks:
- Highly brittle to harmless IR shape changes, runtime call ordering, or metadata naming changes.
- Assumes current lowering strategy for copyin uses pointer comparison plus explicit copy and barrier.
- Target-specific ABI details mean similar tests usually need separate variants per architecture.

Study notes:
- The repeated “copyin.not.master” block is the main pattern to learn.
- The strongest contrast is between `parallel for`/`parallel for simd` and `parallel master`: same copyin prologue, different body lowering.
- The SIMD case is notable for access-group metadata and lack of the final barrier pattern used in plain `parallel for`.
