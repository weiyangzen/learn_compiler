# Research: sources/llvm-project/clang/test/OpenMP/target_teams_codegen_registration.cpp

Source group: `group-005943-e7e3cfb61947`
Grouped report: `Docs/researches/groups/group-005943-e7e3cfb61947_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_codegen_registration.cpp`
- Purpose: regression test for Clang OpenMP `target teams` offload entry registration on both host and target-device compilations, including PCH, `-fopenmp-version=45`, plain `-fopenmp`, and `-fopenmp-simd` negative coverage.
- Important configuration: wide `RUN:` matrix over `powerpc64le` and `i386`; host/device split via `-fopenmp-is-target-device` plus `-fopenmp-host-ir-file-path`; `SIMD-ONLY*` checks assert that SIMD-only mode emits no `__kmpc` or `__tgt` runtime calls.
- Important symbols: structs `SA`..`SE` and template `ST<x>` place `#pragma omp target teams` in methods, constructors, and destructors; globals `a1`, `a2`, `b1`, `b2`, `c1`, `d1`, `e1`, `t1`, `t2` exercise init-priority grouping; `bar` adds an extra standalone target region.
- IR expectations: checks cover emitted types, offload entry type `[[ENTTY]]`, target region symbol names `__omp_offloading_*`, `llvm.global_ctors` priorities `500/501/65535`, presence/absence of weak entry constants, and `!omp_offload.info` metadata for 12 regions.
- Dependencies/integration: tightly coupled to Clang CodeGen’s offload registration pipeline, global ctor synthesis, target-region naming, and metadata emission; also validates that host-only builds without target flags suppress target registration.
- Risks: brittle by design against IR layout, mangling, ctor ordering, metadata shape, and runtime ABI changes; duplicated RUN matrices increase maintenance cost.
- Study notes: this is a dense “whole pipeline” test for registration semantics, not target execution correctness; the init-priority cases are useful for understanding how offloaded regions inside global object lifetimes are grouped into startup functions.
