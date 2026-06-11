# Research: sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_ast_print.cpp

Source group: `group-005852-b0cd003df186`
Grouped report: `Docs/researches/groups/group-005852-b0cd003df186_research.md`

## `sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_ast_print.cpp`

- Purpose: AST-printing regression test for `#pragma omp distribute parallel for`, verifying that Clang preserves canonical printed clause spelling across OpenMP 4.5, 5.0, 5.1, and 6.0 parsing modes.
- Important symbols: `struct S`, template base `S7<T>`, derived `S8`, template function `tmain<T, N>`, `foo`, and `main`. These provide coverage for member lookup spellings (`a`, `this->a`, `T::a`, `S7<S>::a`), lambda bodies, nested loops, and many clause combinations.
- Configuration matrix: `RUN:` lines test `-fopenmp` and `-fopenmp-simd`, PCH/non-PCH, and version switches `-fopenmp-version=45/51/60` plus `OMP5`/`OMP51` macros. `FileCheck` prefixes `OMP45`, `OMP50`, `OMP51` validate version-specific printed pragmas.
- Clause coverage: `private`, `firstprivate`, `lastprivate`, `collapse`, `schedule`, `dist_schedule`, `default`, `copyin`, `allocate`, `if`, `num_threads`, `shared`, `reduction`, and OpenMP 5.x `order(concurrent)` / `order(reproducible: concurrent)` plus `reduction(task,+:c)`.
- Dependencies/integration role: This is a front-end pretty-print test, not a runtime/codegen test. It depends on the parser, semantic analysis, AST representation, and AST printer agreeing on normalized clause forms, especially for inherited members and version-gated syntax.
- Notable checks: Member access is intentionally normalized in printed output, e.g. `private(a)` becomes `private(this->a)`; template-dependent and base-qualified accesses are preserved distinctly (`private(T::a)`, `private(this->S7<S>::a)`, `private(this->S::a)`). Loop nests and lambda bodies are also checked to ensure the pragma remains attached to the intended statement structure.
- Risks/regression points: AST printing is sensitive to semantic rewrites of member expressions and to OpenMP version gating. Changes in how dependent base members are represented could silently alter printed text even if semantics remain correct, so these checks guard against user-visible pragma/source round-trip drift.
- Study notes: The file is best read as three layers: inheritance/member-name normalization (`S7`, `S8`), generic clause formatting (`tmain`, `foo`), and version-specific syntax in `main`. The `CHECK` comments document the expected canonical source form more clearly than the raw C++ bodies.
