# Research: sources/llvm-project/clang/test/OpenMP/single_firstprivate_messages.cpp

Source group: `group-005916-364459b1abe1`
Grouped report: `Docs/researches/groups/group-005916-364459b1abe1_research.md`

## `sources/llvm-project/clang/test/OpenMP/single_firstprivate_messages.cpp`
Diagnostic coverage for `single firstprivate` syntax and Sema, again split across `-fopenmp` and `-fopenmp-simd`. Symbols like incomplete `S1`, copy-restricted `S4/S5`, threadprivate `h` and `A::x`, references `j`, and templated `foomain` are arranged to test malformed clauses, non-variables, incomplete or inaccessible copy construction, threadprivate rejection, and the rule that firstprivate variables must be shared. It integrates with Clang’s parser and data-sharing analysis, plus `allocate(...)` clause parsing on the same directive. Risks are around predicate diagnostics for predetermined-private locals, reference handling, and C++ copy-ctor accessibility; study the contrast between valid arrays/statics and invalid automatic/private/reduction cases.
