# Research: sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_private_codegen.cpp

Source group: `group-005856-2c25655ab18f`
Grouped report: `Docs/researches/groups/group-005856-2c25655ab18f_research.md`

## `sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_private_codegen.cpp`
- Purpose: codegen regression test for `private(...)` on `distribute parallel for`, verifying host/offload IR shape for both lambda and non-lambda cases, plus templated class/object privatization.
- Important symbols: template `S<T>` with ctor/dtor and conversion operator forces non-trivial private storage; `tmain<T>()` and `main()` create private scalars, arrays, references, statics, and captured variables; `LAMBDA` switches between lambda capture codegen and direct local-variable codegen.
- Configuration: extensive `RUN:` matrix covers `powerpc64le` and `i386`, `-fopenmp` and `-fopenmp-simd`, and PCH/non-PCH flows. `FileCheck` prefixes `CHECK1/3/9/11` distinguish arch and source variant; SIMD-only runs assert absence of `__kmpc`/`__tgt`.
- Dependencies: generated IR must match OpenMP runtime entrypoints such as `__tgt_target_kernel`, `__kmpc_fork_teams`, `__kmpc_fork_call`, `__kmpc_for_static_init_4`, and object lifetime code for private copies.
- Integration role: validates that `private` on the combined directive allocates per-thread/per-team temporaries, runs constructors for class/array privates, preserves ref-like semantics via copied pointees, and emits destructor cleanup after loop completion and offload fallback.
- Risks: highly brittle to IR naming, calling conventions, ABI layout differences, and runtime lowering details; even benign refactors in OpenMP lowering or aggregate construction order can require check updates. Duplicate `private` entries (`s_arr`, `var`) are also part of coverage.
- Study notes: the key pattern is two-stage outlining for `teams` then `parallel for`; compare `CHECK9`/`CHECK11` to see 64-bit vs 32-bit pointer-width effects, and compare lambda vs non-lambda branches to see capture materialization.
