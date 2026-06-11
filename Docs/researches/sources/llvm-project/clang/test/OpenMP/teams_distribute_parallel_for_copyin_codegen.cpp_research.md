# Research: sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_copyin_codegen.cpp

Source group: `group-005992-a7ec404178b9`
Grouped report: `Docs/researches/groups/group-005992-a7ec404178b9_research.md`

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_copyin_codegen.cpp`
- Purpose: codegen regression test for `copyin` on `target teams distribute parallel for`, especially with `threadprivate` globals and lambda captures.
- Configuration: base mode uses `CHECK` with both direct compile and PCH on `powerpc64le` and `i386`; `LAMBDA` adds C++11 lambda coverage with separate `CHECK9`; `-fopenmp-simd` variants confirm absence of runtime/offload calls.
- Important symbols: global `int x` marked `#pragma omp threadprivate(x)`, template `tmain<T>()`, `main`, and lambda call operators such as `"_ZZ4mainENK3$_0clEv"` and nested lambda helpers in the IR checks.
- Dependencies visible in checks: TLS access via `llvm.threadlocal.address.p0` and wrapper `_ZTW1x`; offload/runtime entrypoints `__tgt_target_kernel`, `__kmpc_fork_teams`, `__kmpc_fork_call`, `__kmpc_for_static_init_4`, `__kmpc_for_static_fini`.
- Integration role: validates that `copyin(x)` is lowered by reading the host threadprivate instance, packaging it as a scalar kernel argument, and threading it through outlined team/parallel functions; also checks that ordinary local arrays are separately mapped and that lambda captures survive outlining.
- Risks: highly IR-shape-sensitive, especially around TLS materialization, argument packing order, lambda closure layout, and pointer-size differences between 64-bit and 32-bit targets.
- Study notes: unlike array mapping, `copyin` here copies the current host TLS value of `x` into the outlined region as an explicit argument. The outlined bodies then treat `x` as a by-reference scalar parameter while loop indices remain OpenMP-scheduled locals.
