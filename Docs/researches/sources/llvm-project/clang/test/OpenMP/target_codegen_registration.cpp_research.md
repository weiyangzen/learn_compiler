# Research: sources/llvm-project/clang/test/OpenMP/target_codegen_registration.cpp

Source group: `group-005919-19638bf3c3c5`
Grouped report: `Docs/researches/groups/group-005919-19638bf3c3c5_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_codegen_registration.cpp`
- Purpose: end-to-end OpenMP offloading registration test for both host and target-device codegen, including PCH round-trips, `-fopenmp` vs `-fopenmp-simd`, and “no target triple” behavior.
- Important symbols/config:
  - `SA`..`SE` and template `ST<x>` deliberately place `#pragma omp target` in methods, ctors, and dtors to force many offload entries.
  - Globals `a1`, `a2`, `b1`, `b2`, `c1`, `d1`, `e1`, `t1`, `t2` exercise `init_priority(500/501/default)` and constructor registration ordering.
  - `bar(int)` triggers all methods plus an extra standalone target region.
  - FileCheck asserts:
    - emitted struct types and global object storage,
    - twelve offloading entry names (`__omp_offloading_*`),
    - `@llvm.global_ctors` layout and priority buckets,
    - `!omp_offload.info` metadata entries,
    - absence of `__tgt_target` in cases that should not emit runtime offload calls.
- Dependencies: Clang cc1 OpenMP front-end, offload registration naming scheme, LLVM IR metadata, host IR handoff via `-fopenmp-host-ir-file-path`.
- Integration role: regression coverage for the contract between semantic OpenMP region discovery, global ctor emission, and host/device symbol registration.
- Risks: very brittle to intentional naming, metadata, ctor-count, or map-entry layout changes; heavily coupled to current offloading ABI conventions.
- Study notes: this is the main “registration matrix” test; read it as host registration coverage first, then target-device weak-definition/metadata coverage.
