# Research: sources/llvm-project/clang/test/OpenMP/target_parallel_codegen_registration_naming.cpp

Source group: `group-005932-d6c141bab028`
Grouped report: `Docs/researches/groups/group-005932-d6c141bab028_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_parallel_codegen_registration_naming.cpp`
- Purpose: validates naming stability for `target parallel` offload entry functions when regions appear directly in a function and inside a lambda nested in an OpenMP parallel region.
- Important symbols/configuration: `nested(int)` is the only test body; check vars `[[NNAME]]`, `[[LNAME]]`, `[[PNAME]]`, `[[FILEID]]`, `[[T1L]]`, `[[T2L]]`; host/device split via `CHECK` and `TCHECK`; `-fopenmp-simd` paths assert no runtime/offload symbols.
- Dependencies: depends on Clang’s mangling of function names, lambda call operators, outlined parallel helpers (`__kmpc_fork_call`), offload name format `__omp_offloading_<fileid>_<func>_l<line>`, and `!omp_offload.info`.
- Integration role: specifically covers name attribution of offload metadata to the enclosing function `nested`, not the lambda helper, while still generating distinct line-based offload entries for two target regions.
- Risks/study notes: sensitive to line movement and naming policy changes; good file for understanding how Clang threads source function identity through nested outlining.
