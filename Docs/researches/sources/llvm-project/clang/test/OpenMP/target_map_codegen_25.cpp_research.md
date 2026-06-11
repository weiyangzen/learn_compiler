# Research: sources/llvm-project/clang/test/OpenMP/target_map_codegen_25.cpp

Source group: `group-005927-1be2d702879a`
Grouped report: `Docs/researches/groups/group-005927-1be2d702879a_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_map_codegen_25.cpp`
- Purpose: validates mapping of class members used inside `#pragma omp target` regions nested within an `omp parallel` where some members are `firstprivate` and others `private`.
- Important symbols/configuration: `struct CC` with `fA`, `fB` references, `pA`, `pB`; constructor launches `#pragma omp parallel firstprivate(fA,fB) private(pA,pB)` and then four target regions mapping each member separately; `CK26` prefixes and parallel-runtime check via `__kmpc_fork_call`.
- Dependencies: depends on both OpenMP host parallel lowering and target offload lowering, especially use of the privatized instance pointer passed into target outlined functions.
- Integration role: ensures target mapping inside a parallel-private context uses the private/firstprivate instance, not the original object, for both scalar and reference members.
- Risks: checks are tightly coupled to private object representation and pointer plumbing; changes in how parallel privatization is represented could break many expectations.
- Study notes: all four regions have the same structural pattern; the differentiator is whether the member access becomes integer or float loads/stores. The post-region checks explicitly confirm the target outlined function dereferences the privatized object pointer.
