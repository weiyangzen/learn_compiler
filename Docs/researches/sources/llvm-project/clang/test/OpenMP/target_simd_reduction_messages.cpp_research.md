# Research: sources/llvm-project/clang/test/OpenMP/target_simd_reduction_messages.cpp

Source group: `group-005942-9f88d4a4b4fb`
Grouped report: `Docs/researches/groups/group-005942-9f88d4a4b4fb_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_simd_reduction_messages.cpp`
Purpose: exhaustive diagnostic test for `target simd reduction(...)` across OpenMP 4.5, 5.1, 5.2, and 6.0, with both full OpenMP and SIMD-only modes. It validates parsing, operator legality, type constraints, object-sharing rules, and version-specific behavior.

Important symbols/configuration:
- Dense `// RUN:` matrix varies `-fopenmp-version` and C++ language mode.
- `expected,omp45/omp51/omp52/omp60` tags encode version-dependent diagnostics:
  - `-` reduction deprecation in 5.2
  - changed accepted identifiers in 6.0
  - `uses_allocators` rejection on OpenMP 4.5
  - `task` modifier rejection on `target simd`
- Test fixtures:
  - `S2`, `S3`, `S4`, `S5`, `S6` cover overloaded operators, constness, inaccessible constructors, and assignment failures.
  - `h`, `k`, `A::x` cover threadprivate restrictions.
  - `tmain<T>` forces the same checks through templates and different arithmetic types.

Dependencies/integration role:
- Targets Clang OpenMP reduction sema, version gating, and C++ overload/access resolution.
- Also checks interaction with `allocate(...)` and `uses_allocators(...)` on the same directive.

Risks:
- Extremely sensitive to standard-version and OpenMP-version diagnostic text.
- Many multi-error lines intentionally stack parser/sema failures; a parser recovery change can shift later diagnostics.
- Template instantiation notes are part of the contract here.

Study notes:
- Good reference for what reduction list items may be: variables, array elements/sections only.
- Shows key failures: incomplete types, const-qualified objects, threadprivate vars, non-shared references, duplicate appearances, invalid operators for operand type, and inability to synthesize reduction temporaries/assignments.
