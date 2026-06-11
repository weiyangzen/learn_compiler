# Research: sources/llvm-project/clang/test/OpenMP/parallel_master_taskloop_reduction_messages.cpp

Source group: `group-005901-ebd7382feca6`
Grouped report: `Docs/researches/groups/group-005901-ebd7382feca6_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_master_taskloop_reduction_messages.cpp`
- Purpose: exhaustive diagnostics for `reduction(...)` on `parallel master taskloop` across OpenMP 4.5, 5.0, 5.2, and 6.0, plus `-fopenmp-simd`.
- Important symbols/config: helper classes `S1`..`S7`, declared/static/threadprivate variables, references `j/p/r/q`, template `tmain`, and tests for builtin operators, declared reductions, array/array-section legality, duplicate clauses, `nogroup`, `task` modifier syntax, and allocator warnings.
- Dependencies: versioned `-verify=expected,omp45/omp50/omp52/omp60`, OpenMP reduction semantic rules, C++ operator lookup/access control, and task-based reduction restrictions.
- Integration role: anchors front-end behavior for malformed reduction syntax, invalid identifiers, non-addressable items, const/shared/threadprivate exclusions, operator availability, same-object-in-all-threads requirements, and version-specific deprecation or grammar differences.
- Risks: this file is exceptionally diagnostic-fragile because it mixes parser recovery, version branching, template instantiation, and overloaded operator notes; OpenMP 6.0 operator-set changes already require split expectations.
- Study notes: use this file to distinguish generic reduction rules from task-specific ones: task reductions additionally forbid `nogroup` combinations and rely heavily on “same referenced object in all threads” analysis for references and privatized variables.
