# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_simd_codegen_registration_naming.cpp

Source group: `group-005965-c9ae7e3d6e5f`
Grouped report: `Docs/researches/groups/group-005965-c9ae7e3d6e5f_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_simd_codegen_registration_naming.cpp`
- Purpose: focused naming test for offload entry symbols generated from nested scopes: a normal function target region plus one inside a lambda wrapped by `parallel`.
- Important symbols/configuration: `nested(int)` is the only source function; local lambda `F` contains a `parallel` region with an inner `target teams distribute simd`. Checks bind `[[NNAME]]`, `[[LNAME]]`, and `[[PNAME]]` to ensure offload symbols inherit the enclosing function identity instead of lambda-specific naming noise.
- Dependencies: same Clang/FileCheck/PCH host-device matrix as the registration test, with `-fopenmp` and `-fopenmp-simd` variants.
- Integration role: guards the compiler’s offload symbol naming and metadata production for nested outlined regions, especially when host outlining (`__kmpc_fork_call`) and device outlining coexist.
- Risks: fragile against any renaming policy change for lambdas, outlined parallel helpers, or offload entry symbol formatting; line-number-sensitive checks (`_l...`) intentionally lock in source-location encoding.
- Study notes: concise example of the relationship between host outlined helpers and device entry symbols; the metadata checks show both target regions should map back to the enclosing function name string, not the lambda helper name.
