# Research: sources/llvm-project/clang/test/OpenMP/ordered_messages.cpp

Source group: `group-005893-af1cf7b2df09`
Grouped report: `Docs/researches/groups/group-005893-af1cf7b2df09_research.md`

## `sources/llvm-project/clang/test/OpenMP/ordered_messages.cpp`
- Purpose: Diagnostics test for `#pragma omp ordered`, covering semantic restrictions, clause parsing, OpenMP-version differences, and interaction with `simd`.
- Important configuration: `RUN` lines use `-verify`, `-ferror-limit 100`, multiple language modes, and a split verification mode for OpenMP 5.2 (`-verify=expected,omp52 -fopenmp-version=52`).
- Important symbols/configuration: Uses `expected-error`, `expected-warning`, `expected-note`, and `omp52-error` annotations as the primary oracle. Template `foo<T>()`, non-template `foo()`, and `xxx(int)` provide contexts for warnings and template-instantiation diagnostics.
- Dependencies: Clang parser/Sema for OpenMP directives, regular C++ diagnostics, `_OPENMP`/`__cplusplus` feature gating, and warning flow analysis (`-Wuninitialized`).
- Integration role: Acts as a specification-style regression suite for ordered-region nesting rules, immediate-substatement bans, clause multiplicity, dependence vector syntax, and the OpenMP 5.2 rename from `depend` to `doacross`.
- Risks: Extremely coupled to exact diagnostic wording and note placement. Some cases intentionally duplicate coverage across template and non-template forms, which increases maintenance cost when diagnostics evolve.
- Study notes: The main themes are: only one ordered directive per enclosing ordered loop body, ordered constructs cannot appear inside `simd`, `ordered(2)` requires two associated loops, and 5.2 introduces stricter `doacross(source:/sink:)` syntax including `omp_cur_iteration` forms.
