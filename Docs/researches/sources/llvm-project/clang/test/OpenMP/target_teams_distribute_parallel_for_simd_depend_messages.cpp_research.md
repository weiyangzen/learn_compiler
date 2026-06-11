# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_simd_depend_messages.cpp

Source group: `group-005957-939734977aee`
Grouped report: `Docs/researches/groups/group-005957-939734977aee_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_simd_depend_messages.cpp`

- Purpose: negative diagnostic test for `#pragma omp target teams distribute parallel for simd depend(...)` parsing and semantic validation. It checks recovery and exact error selection across OpenMP 4.5, 5.0, and 5.1, both with full OpenMP and `-fopenmp-simd`.
- Important configuration: `// RUN:` lines drive `%clang_cc1 -verify` with version-tagged expectations (`omp4`, `omp5`, `omp51`) and `-Wuninitialized`. The test relies on `expected-error`, `expected-warning`, and `expected-note` comments matching emitted diagnostics.
- Important symbols:
  - `foo()` and the `for` loops provide a minimal directive body.
  - `foobool(int)` supplies a non-lvalue/function-call expression for invalid `depend` items.
  - `struct S1;` is forward-declared to trigger “does not refer to a value”.
  - `class vector { int operator[](int); }` makes `vec[1]` syntactically index-like but semantically not an addressable array element.
  - `typedef float V __attribute__((vector_size(16)));` plus `V a;` probes GNU vector element handling.
  - `auto arr = x;` intentionally introduces an undeclared identifier error before later `arr[0]` use, exercising error recovery on invalid dependent expressions.
- Dependencies: Clang frontend `cc1`, OpenMP clause parser/sema, C++11 mode, GNU `vector_size` attribute, and LLVM lit `-verify` infrastructure.
- Integration role: regression coverage for the combined target/offload directive’s `depend` clause, especially version-specific grammar differences such as `depobj`, `inoutset`, and modifier handling. It ensures diagnostics stay stable while parser recovery continues through many malformed forms.
- Risks:
  - Very coupled to exact diagnostic wording and OpenMP-version branching, so legitimate diagnostic improvements can require mass expectation updates.
  - Earlier intentional invalid code (`x`, malformed array sections) may affect downstream recovery behavior; this is useful coverage but can make failures noisy.
  - The file mixes syntax errors, semantic type checks, and array-section rules, so a parser change can shift which diagnostic is primary.
- Study notes:
  - OpenMP 4.5 only accepts `in/out/inout/mutexinoutset`; 5.0 adds `depobj`; 5.1 adds `inoutset`.
  - Many cases distinguish allowed dependency objects from expressions that merely look indexable (`vec[1]`, vector element access, function calls).
  - Array-section diagnostics cover missing bounds, negative lengths, zero-length sections, nested sections, and unknown-bound arrays.
