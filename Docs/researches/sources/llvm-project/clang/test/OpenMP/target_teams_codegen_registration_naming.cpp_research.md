# Research: sources/llvm-project/clang/test/OpenMP/target_teams_codegen_registration_naming.cpp

Source group: `group-005943-e7e3cfb61947`
Grouped report: `Docs/researches/groups/group-005943-e7e3cfb61947_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_codegen_registration_naming.cpp`
- Purpose: focused naming test ensuring `target teams` outlined-function names remain stable when regions appear in a normal function and inside a lambda nested under `parallel`.
- Important configuration: host and device codegen paths for `powerpc64le` and `i386`, plus PCH coverage; `-fopenmp-simd` variants assert no OpenMP runtime/offload emission.
- Important symbols: `nested(int)` contains one direct `target teams` region and one inside lambda `F` under `#pragma omp parallel`; FileCheck captures `[[NNAME]]`, lambda wrapper `[[LNAME]]`, parallel helper `[[PNAME]]`, and two line-based target region names.
- IR expectations: host checks ensure calls from `nested` and the parallel helper reach `__omp_offloading_<fileid>_<function>_l<line>` symbols; device checks ensure matching target-side definitions; metadata must contain exactly two `!omp_offload.info` entries keyed by the same enclosing function name but different line numbers.
- Dependencies/integration: exercises the interaction between AST context naming, lambda codegen, parallel outlining, and offload-entry metadata generation.
- Risks: sensitive to naming policy, mangling, and line-number movement; any refactor in lambda outlining or metadata naming can require synchronized FileCheck updates.
- Study notes: the key behavior is that nested/lambda-contained target regions are named from the enclosing function identity plus source line, not from anonymous lambda-only identities.
