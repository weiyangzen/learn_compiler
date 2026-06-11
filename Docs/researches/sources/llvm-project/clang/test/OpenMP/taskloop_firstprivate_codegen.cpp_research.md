# Research: sources/llvm-project/clang/test/OpenMP/taskloop_firstprivate_codegen.cpp

Source group: `group-005981-7da41f098dae`
Grouped report: `Docs/researches/groups/group-005981-7da41f098dae_research.md`

## `sources/llvm-project/clang/test/OpenMP/taskloop_firstprivate_codegen.cpp`
- Purpose: IR codegen test for `taskloop firstprivate`, with scalar, array, class, aligned variable, lambda/block captures, static globals, and VLA/array parameters under alternate compile modes.
- Important symbols/configuration: template `S<T>` provides copy ctor/dtor behavior; `tmain<T>()` and `main()` exercise duplicated class/array entries in `firstprivate`; `LAMBDA`, `BLOCKS`, and `ARRAY` modes validate capture rewriting in lambdas/blocks and array parameter handling; checks inspect private-storage layout, copy construction, memcpy of arrays, mapping helpers, duplicator function, and destructor hook emission.
- Dependencies: OpenMP taskloop lowering, C++ copy construction/destruction semantics, lambda/block capture codegen, runtime task descriptor ABI.
- Integration role: Verifies that firstprivate values are materialized in task-private storage correctly and remapped into the outlined task entry, including complex class-array cases.
- Risks: Highly coupled to task-private layout and helper function generation. Duplicate firstprivate entries and aligned storage make this especially sensitive to codegen refactors.
- Study notes: Compare with the lastprivate codegen file: firstprivate emphasizes initial copy-in plus destructor cleanup, but not write-back to original variables.
