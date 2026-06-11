# Research: sources/llvm-project/clang/test/OpenMP/remarks_parallel_in_multiple_target_state_machines.c

Source group: `group-005909-fd2c2f8280d0`
Grouped report: `Docs/researches/groups/group-005909-fd2c2f8280d0_research.md`

## `sources/llvm-project/clang/test/OpenMP/remarks_parallel_in_multiple_target_state_machines.c`
- Purpose: checks optimization remarks emitted when OpenMP target kernels with multiple nested/indirect parallel regions are rewritten into custom state machines.
- Important configuration: host/device split compilation with `-Rpass=openmp-opt -Rpass-analysis=openmp-opt`; duplicated device RUN line ensures stable remark behavior.
- Important symbols: `baz` is marked `[[omp::assume("omp_no_openmp")]]`; `bar1` and `bar2` each contain a plain `#pragma omp parallel`; `foo1`, `foo2`, `foo3` create separate `target teams` kernels; weak `__kmpc_target_init` tests inability to internalize runtime hooks.
- Dependencies: depends on the OpenMP optimizer’s remark pipeline and on device compilation using host IR via `-fopenmp-host-ir-file-path`.
- Integration role: verifies remark IDs and scenarios: `OMP131` for customized generic-mode kernel rewriting, `OMP121` when a call blocks SPMD conversion, `OMP101` for unknown-use parallel regions, `OMP140` for weak runtime call internalization failure, and repeated `OMP170` deduplication remarks for `__kmpc_global_thread_num`.
- Risks covered: silent loss or duplication of optimization remarks, incorrect state-machine rewrite heuristics across multiple kernels in one TU, and accidental remark emission for already-SPMD regions.
- Study notes: `foo1`/`foo2`/`foo3` differ mainly in how many indirect parallel regions they expose through `bar1`/`bar2`; `spmd()` is a negative test proving the remarks are specific to generic-mode kernels, not all target+parallel constructs.
