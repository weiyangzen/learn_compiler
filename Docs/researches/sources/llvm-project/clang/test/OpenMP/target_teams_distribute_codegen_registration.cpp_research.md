# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_codegen_registration.cpp

Source group: `group-005944-e537cf4130a1`
Grouped report: `Docs/researches/groups/group-005944-e537cf4130a1_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_codegen_registration.cpp`
Purpose: end-to-end IR regression test for `#pragma omp target teams distribute` registration on both host and device compilations, including PCH reuse, OpenMP 4.5/default mode, and `-fopenmp-simd` negative cases.

Important symbols/configuration:
- `RUN:` matrix covers `powerpc64le` and `i386`, host IR, device IR via `-fopenmp-is-target-device -fopenmp-host-ir-file-path`, and `SIMD-ONLY*` checks that no `__kmpc`/`__tgt` symbols appear.
- Types and globals under check: `SA`/`SB`/`SC`/`SD`/`SE`/`ST<x>`, globals `a1`..`t2`, `llvm.global_ctors`, offload entry type `[[ENTTY]]`, and `!omp_offload.info`.
- `init_priority(500)` / `501` globals are used to validate ctor bucketing and ordering.

Dependencies/integration role:
- Exercises Clang OpenMP codegen, offload entry registration, ctor synthesis, mangled-name generation, and host/device metadata handshake.
- Uses constructors, destructors, member functions, templates, and `if(target: 0)` to force multiple distinct target regions.

Risks:
- Very brittle to line-number shifts, mangling changes, ctor priority regrouping, or altered offload-region counting.
- The test hardcodes 12 offload regions and specific ctor distribution; any frontend deduplication or outlining changes will break it.

Study notes:
- `SE::foo()` uses `if(target: 0)` to verify registration/IR behavior without a runtime offload call expectation.
- The target-device (`TCHECK`) half confirms weak offload entry emission, while `CHECK-NTARGET` verifies no target registration when `-fopenmp-targets` is absent.
