# Research: sources/llvm-project/clang/test/OpenMP/target_simd_codegen_registration_naming.cpp

Source group: `group-005941-128ad54c7481`
Grouped report: `Docs/researches/groups/group-005941-128ad54c7481_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_simd_codegen_registration_naming.cpp`
Purpose: focused naming test for nested `target simd` regions inside a normal function and inside a lambda reached through `parallel`. Key symbols are `nested`, lambda `F`, generated offload names `__omp_offloading_<fileid>_<func>_l<line>`, and the parallel helper `PNAME`; integration role is proving metadata and emitted symbols use the enclosing function identity plus source line, not unstable lambda-only names, and the main risk is name-collision or line-number instability when code structure changes.
