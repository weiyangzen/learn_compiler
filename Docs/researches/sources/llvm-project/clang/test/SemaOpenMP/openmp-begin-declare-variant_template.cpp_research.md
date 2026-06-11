# Research: sources/llvm-project/clang/test/SemaOpenMP/openmp-begin-declare-variant_template.cpp

Source group: `group-006091-703b86465d1d`
Grouped report: `Docs/researches/groups/group-006091-703b86465d1d_research.md`

## `sources/llvm-project/clang/test/SemaOpenMP/openmp-begin-declare-variant_template.cpp`
Purpose: regression around `begin declare variant` plus templates and explicit instantiation. Important symbols: `#pragma omp begin declare variant match(implementation={extension(allow_templates)})`, templated `f(T)`, deleted overload `f()`, explicit instantiation `f<float>`. Dependencies: OpenMP variant parsing and template lookup. Integration role: documents current behavior where the instantiation refers to an undefined template specialization. Risks: comment says “FIXME”, so semantics may intentionally change later. Study notes: useful as a specification-gap marker, not settled policy.
