# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_simd_codegen_registration.cpp

Source group: `group-005956-1026cdb795fb`
Grouped report: `Docs/researches/groups/group-005956-1026cdb795fb_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_simd_codegen_registration.cpp`
- Purpose: regression test for OpenMP offload registration/codegen around `#pragma omp target teams distribute parallel for simd`, covering host IR, device IR, PCH reuse, `-fopenmp` vs `-fopenmp-simd`, explicit OpenMP 4.5 and default-version modes, and “no target flags” behavior.
- Important symbols: `SA`, `SB`, `SC`, `SD`, `SE`, and template `ST<x>` place target regions in methods, ctors, and dtors; globals `a1`, `a2`, `b1`, `b2`, `c1`, `d1`, `e1`, `t1`, `t2` exercise static initialization ordering via `init_priority(500/501)`; `bar()` adds a normal function-scope target region.
- Configuration under test: `RUN:` lines cover `powerpc64le` and `i386`, host/device split via `-fopenmp-is-target-device` and `-fopenmp-host-ir-file-path`, and negative modes `SIMD-ONLY*`/`CHECK-NTARGET` that must not emit `__kmpc`/`__tgt`.
- IR contracts: checks assert emitted type layouts, target entry name strings (`__omp_offloading_*`), `@llvm.global_ctors` contents/priorities, exactly 12 offload entry points, and `!omp_offload.info` metadata entries keyed to specific mangled functions.
- Dependencies/integration: relies on Clang cc1 OpenMP front-end, libomptarget entry naming, ctor registration lowering, and FileCheck matching of host/device ABI-visible IR.
- Risks: highly brittle to changes in offload naming, ctor aggregation order, metadata shape, region counts, or target runtime API lowering; line-number-based names and weak/global emission details are especially churn-prone.
- Study notes: read this as a matrix test. `CHECK` = host registration, `TCHECK` = device-side outlined entry visibility, `SIMD-ONLY*` = pragma parsed without runtime/offload lowering, `CHECK-NTARGET` = OpenMP enabled but no target backend configured.
