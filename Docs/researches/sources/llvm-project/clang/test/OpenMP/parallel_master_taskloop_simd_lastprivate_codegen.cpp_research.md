# Research: sources/llvm-project/clang/test/OpenMP/parallel_master_taskloop_simd_lastprivate_codegen.cpp

Source group: `group-005904-69dfa5f98e2d`
Grouped report: `Docs/researches/groups/group-005904-69dfa5f98e2d_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_master_taskloop_simd_lastprivate_codegen.cpp`
- Purpose: IR-level regression test for lowering `#pragma omp parallel master taskloop simd` with `lastprivate`, across full OpenMP runtime mode and `-fopenmp-simd` mode.
- Configuration is driven by many `RUN:` lines and `CHECK1/3/4/5/6/7/9/10/11/12` prefixes, covering normal code, PCH reuse, lambdas, blocks, VLA/array cases, and `linear` loop lowering.
- Key source symbols are `template<class T> struct S`, `template<typename T> T tmain()`, `main()`, `array_func`, and `loop()`. These are deliberately small harnesses that trigger class construction, array handling, aligned locals, static storage, and reference capture patterns.
- The `CHECK1` family validates runtime-based lowering: outlined functions, `__kmpc_fork_call`, `__kmpc_master`, `__kmpc_taskgroup`, `__kmpc_omp_task_alloc`, `__kmpc_taskloop`, task-dup helpers, private mapping helpers, and destructor callbacks. It also checks copy-back for `lastprivate` values and destructor order for class/array privates.
- The `CHECK7` family validates `-fopenmp-simd` behavior, where the same source is lowered as a direct loop with local privatized temporaries rather than task-runtime calls. This contrast is the main integration point: same front-end construct, different lowering path depending on mode.
- ABI-sensitive details under test include alignment (`aligned(128)`), aggregate layout, constructor/destructor emission, block/lambda capture layout, and correct copy sizes for scalar vs class-array lastprivate state.
- Main risk: these tests are intentionally brittle to IR shape and runtime ABI details; even benign codegen refactors can require large check updates. Study note: compare `CHECK1` vs `CHECK7` first, then compare lambda/block variants to see how capture lowering feeds the same lastprivate machinery.
