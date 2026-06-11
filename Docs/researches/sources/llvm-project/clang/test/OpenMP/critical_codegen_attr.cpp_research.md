# Research: sources/llvm-project/clang/test/OpenMP/critical_codegen_attr.cpp

Source group: `group-005846-0c612ad62ca0`
Grouped report: `Docs/researches/groups/group-005846-0c612ad62ca0_research.md`

## `sources/llvm-project/clang/test/OpenMP/critical_codegen_attr.cpp`
Purpose: same core coverage as `critical_codegen.cpp`, but for C++ attribute syntax `[[omp::directive(...)]]` and `[[omp::sequence(...)]]`. Important symbols mirror the pragma test: `foo`, `main`, `lambda_critical`, `critical_ref`, and `parallel_critical`. Dependencies are attribute parsing/semantic lowering into the same OpenMP runtime ABI plus IRBuilder parity and EH behavior. Integration role: ensures attribute-form OpenMP directives are semantically equivalent to pragma form for critical regions, names, hints, lambda bodies, and combined `parallel`+`critical` sequences. Study note: this is effectively an equivalence test between the two front-end syntaxes.
