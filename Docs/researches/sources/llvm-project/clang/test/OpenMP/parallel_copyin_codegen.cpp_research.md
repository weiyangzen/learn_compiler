# Research: sources/llvm-project/clang/test/OpenMP/parallel_copyin_codegen.cpp

Source group: `group-005893-af1cf7b2df09`
Grouped report: `Docs/researches/groups/group-005893-af1cf7b2df09_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_copyin_codegen.cpp`
- Purpose: IR regression test for `copyin` on `threadprivate` variables in OpenMP parallel regions, covering both non-TLS fallback mode and native TLS mode, plus lambdas, blocks, arrays of class types, and nested parallel copyin.
- Important configuration: Two major modes are exercised: `-fnoopenmp-use-tls` (`CHECK1/3/4/5`) and default TLS (`CHECK11/13/14/15/16`). Preprocessor variants enable `LAMBDA`, `BLOCKS`, `ARRAY`, and `NESTED`.
- Important symbols: Global `volatile int g` with `#pragma omp threadprivate(g)`, template `S<T>` whose constructors read `g`, template `tmain()`, `main()`, `array_func()`, and `foo()` in the nested case. FileCheck focuses on `__kmpc_threadprivate_register`, `__kmpc_threadprivate_cached`, `llvm.threadlocal.address`, barriers, array copy loops, and generated ctors/dtors.
- Dependencies: Clang OpenMP copyin lowering, C++ static/thread-local initialization, TLS ABI, libomp threadprivate runtime, block/lambda codegen, and destructors/array copy assignment.
- Integration role: Demonstrates the two implementation strategies for `threadprivate`: runtime-managed cached copies without TLS, and direct `llvm.threadlocal.address` access with TLS. It also verifies that `copyin` is followed by a barrier and that class/array objects use assignment or elementwise copy rather than raw byte copy where needed.
- Risks: Very high maintenance surface because it combines alignment-sensitive globals, constructor side effects, platform-specific section names (Darwin vs Linux), and multiple preprocessor variants. Any change in threadprivate lowering or TLS initialization order can ripple through many checks.
- Study notes: The most instructive split is runtime-managed threadprivate versus native TLS. Non-TLS mode uses `__kmpc_threadprivate_cached` and explicit master-to-worker copy decisions; TLS mode passes master thread-local addresses into outlined functions and compares them against each worker’s local TLS address before copying.
