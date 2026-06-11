# Research: sources/llvm-project/clang/test/SemaCXX/constant-expression-cxx2b.cpp

Source group: `group-006065-47ac60c9e041`
Grouped report: `Docs/researches/groups/group-006065-47ac60c9e041_research.md`

## `sources/llvm-project/clang/test/SemaCXX/constant-expression-cxx2b.cpp`
- Purpose: C++23 transition test for relaxed constexpr bodies, especially static/thread-local locals, `goto`/labels, non-literal local variables, and lambda implicit/explicit constexpr behavior, while preserving C++20 rejection paths.
- Important symbols/config/deps: guarded by `#if __cplusplus > 202002L`; compares `cxx2a` vs `cxx23` diagnostics for functions `f`..`k`, `eval_goto`, explicit constexpr lambdas, implicit constexpr lambdas, dependent lambdas, and thread-local/static constexpr locals.
- Integration role/risk/study: this is mostly about standards-mode gating and diagnostic bifurcation rather than evaluator depth; pay attention to where constructs are permitted syntactically in C++23 but still fail when actually evaluated, since that distinction is the core integration point between parser/Sema rules and constexpr execution.
