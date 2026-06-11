# Research: sources/llvm-project/clang/test/OpenMP/parallel_master_reduction_messages.cpp

Source group: `group-005899-6ae3b5b1710e`
Grouped report: `Docs/researches/groups/group-005899-6ae3b5b1710e_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_master_reduction_messages.cpp`
- **Purpose:** Negative semantic/parser test for `#pragma omp parallel master reduction(...)`, exercised across OpenMP 4.5, 5.0, 5.2, and 6.0, plus `-fopenmp-simd`.
- **Important symbols/configuration:** Dense `// RUN:` matrix with `-verify=expected,omp45/50/52/60`; helper entities `S1`..`S6`, globals `a/b/c/f/h/k/o`, namespace alias `B::x`, and template `tmain<T>` create many reduction item shapes.
- **What it validates:** Missing parentheses/colons, bad identifiers, duplicate reduction items, const/incomplete/threadprivate/shared variables, bad operators, private operator overloads/constructors, non-thread-invariant references, and version-specific behavior like OpenMP 5.2 deprecation of `-` reductions and OpenMP 6.0 removing `-` from builtin identifiers.
- **Dependencies:** Clang Sema OpenMP diagnostics, C++ overload resolution/access control, `threadprivate`, template instantiation, and `-verify` comment matching.
- **Integration role:** Regression net for `parallel master` reduction clause parsing and semantic checks, including `reduction(task, ...)` rejection in unsupported syntax positions.
- **Risks / study notes:** Very brittle to wording/count changes in diagnostics; many `expected-note` multiplicities depend on template instantiations and C++ mode. Good file to study clause legality rules rather than runtime behavior.
