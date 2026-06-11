# Research: sources/llvm-project/clang/test/OpenMP/task_target_device_codegen.c

Source group: `group-005980-d945de2391bf`
Grouped report: `Docs/researches/groups/group-005980-d945de2391bf_research.md`

## `sources/llvm-project/clang/test/OpenMP/task_target_device_codegen.c`
- Purpose: C codegen regression for a `target device(t)` nested inside a `task`, ensuring device expression capture survives task lowering.
- Important configuration: normal OpenMP with PCH; `-fopenmp-simd` checks that no runtime/offloading calls remain in SIMD-only mode.
- Symbols/dependencies: local `int t`, generated offloading entry `__omp_offloading_*`, task private map helper, and task runtime calls.
- Integration role: validates interaction between task capture lowering and target-device expression handling in C mode.
- Risks/study notes: small but ABI-sensitive; useful when tracking capture bugs spanning OpenMP tasking and target offload paths.
