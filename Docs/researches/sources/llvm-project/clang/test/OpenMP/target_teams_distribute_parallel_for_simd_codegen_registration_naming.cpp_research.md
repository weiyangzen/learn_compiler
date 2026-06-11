# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_simd_codegen_registration_naming.cpp

Source group: `group-005956-1026cdb795fb`
Grouped report: `Docs/researches/groups/group-005956-1026cdb795fb_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_simd_codegen_registration_naming.cpp`
- Purpose: verifies offload entry naming for nested contexts, especially a function containing both a direct target region and one inside a lambda nested under `#pragma omp parallel`.
- Important symbols: `nested(int)` is the only source function; `F` is a lambda that contains a `parallel` region and an inner target region. FileCheck captures the mangled function name as `[[NNAME]]`, the lambda thunk as `[[LNAME]]`, and the outlined parallel helper as `[[PNAME]]`.
- Configuration: host and target-device passes are run for `powerpc64le` and `i386`, plus PCH and `-fopenmp-simd` negative coverage. `SIMD-ONLY0/1` again assert no `__kmpc` or `__tgt`.
- IR contracts: checks require two offload functions named with the enclosing function’s mangled name plus line numbers, confirm the lambda/parallel wrapper calls into the second target entry, and validate `!omp_offload.info` contains exactly two metadata records for `nested`.
- Dependencies/integration: exercises the interaction between lambda lowering, OpenMP outlined functions, and offload name generation; confirms host/device agree on region identity.
- Risks: sensitive to mangling, lambda naming, line-number changes, and any refactor of how nested outlined functions are named or attached to metadata.
- Study notes: useful as a minimal companion to the larger registration test; it isolates naming semantics without the ctor/static-registration noise.
