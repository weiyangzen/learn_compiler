# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_simd_codegen_registration.cpp

Source group: `group-005965-c9ae7e3d6e5f`
Grouped report: `Docs/researches/groups/group-005965-c9ae7e3d6e5f_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_simd_codegen_registration.cpp`
- Purpose: end-to-end IR test for `#pragma omp target teams distribute simd` registration on both host and target-device compilations, including PCH reuse, OpenMP 4.5/default modes, and `-fopenmp-simd` suppression cases.
- Important symbols/configuration: `SA`/`SB`/`SC`/`SD`/`SE` and template `ST<x>` place target regions in methods, constructors, and destructors; globals `a1`, `a2`, `b1`, `b2`, `c1`, `d1`, `e1`, `t1`, `t2` exercise global ctor ordering via `init_priority(500/501)`; `bar` adds a standalone target region. `extern int *R` is the shared side-effect sink.
- Dependencies: relies on `%clang_cc1`, `FileCheck`, host/device split via `-fopenmp-is-target-device` and `-fopenmp-host-ir-file-path`, and OpenMP runtime/offload ABI names like `__tgt_*` and `__kmpc_*`.
- Integration role: validates that Clang emits the right offload entry names, `llvm.global_ctors` grouping, weak/device definitions, target-region metadata `!omp_offload.info`, and loop vectorization metadata for combined `target teams distribute simd`.
- Risks: highly brittle to IR naming, ctor registration layout, metadata schema, mangling, or ABI struct layout changes; duplicated RUN matrix increases maintenance cost; comments mention “7 target regions” while checks cover 12 emitted offload entry names/metadata records.
- Study notes: useful as a reference for how global object lifetime hooks create extra offload regions, how `if(target: 0)` is still represented in codegen expectations, and how `-fopenmp-simd` intentionally suppresses both host runtime and target registration artifacts.
