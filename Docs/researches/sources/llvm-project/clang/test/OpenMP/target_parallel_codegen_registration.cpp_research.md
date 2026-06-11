# Research: sources/llvm-project/clang/test/OpenMP/target_parallel_codegen_registration.cpp

Source group: `group-005932-d6c141bab028`
Grouped report: `Docs/researches/groups/group-005932-d6c141bab028_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_parallel_codegen_registration.cpp`
- Purpose: end-to-end IR regression test for `#pragma omp target parallel` registration on both host and target-device compilations, including PCH reuse, OpenMP 4.5/default mode, and `-fopenmp-simd` negative cases.
- Important symbols/configuration: extensive `RUN:` matrix over `powerpc64le` and `i386`; `CHECK`, `TCHECK`, `CHECK-NTARGET`, `SIMD-ONLY*` prefixes; globals `a1`..`t2` with `init_priority`; structs `SA`..`SE` and template `ST<x>` deliberately place target regions in methods/ctors/dtors; `bar()` adds a standalone target region.
- Dependencies: relies on `%clang_cc1`, host bitcode handoff via `-fopenmp-host-ir-file-path`, LLVM IR constructs like `@llvm.global_ctors`, `!omp_offload.info`, offloading entry-name conventions, and absence/presence of `__kmpc`/`__tgt` symbols.
- Integration role: locks down how Clang discovers offload entries across normal functions, template instantiations, static initialization, destructor emission, and host/device compilation boundaries; also checks that plain `-fopenmp` without `-fopenmp-targets` emits no target registration.
- Risks/study notes: very brittle by design because it hard-codes ctor priorities, metadata cardinality, weak/global linkage patterns, and generated name counts; useful for studying how target regions become offload entries and how static object lifetime interacts with registration.
