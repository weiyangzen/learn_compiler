# Research: sources/llvm-project/clang/test/OpenMP/parallel_for_ast_print.cpp

Source group: `group-005894-1ab10b6c8690`
Grouped report: `Docs/researches/groups/group-005894-1ab10b6c8690_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_for_ast_print.cpp`
Purpose: AST-print regression test ensuring OpenMP `parallel for` pragmas round-trip back to source form correctly, including newer clause syntax across OpenMP 5.0/5.1/5.2.

Important symbols/configuration:
- `RUN` matrix covers `-fopenmp` and `-fopenmp-simd`, plus version gates for 5.1 and 5.2 and PCH replay.
- `FileCheck` targets printed pragma text, not IR.
- Main fixtures:
  - `S7<T>` and `S8` validate printing of dependent/member names like `a`, `this->a`, `T::a`, `S7<S>::a`.
  - `tmain<T, N>` exercises large clause sets: `schedule`, `default`, `copyin`, `linear`, `allocate`, `lastprivate(conditional:...)`, `order(...)`, `collapse`, `ordered(N)`, `if(parallel: ...)`, `num_threads`, `reduction`.
  - `main` adds `reduction(task,&:d)` and the OpenMP 5.2 `linear(a: step(-5))` spelling.

Dependencies/integration role:
- Tests pretty-printing/AST serialization behavior rather than execution semantics.
- Ensures version-specific clause spellings survive parsing and AST reconstruction.
- Also checks that nested loops under `parallel for` print in the expected structure.

Risks:
- Printing tests are sensitive to whitespace, qualifier normalization, and canonical name spelling.
- Version-gated expected output can regress when Clang changes pretty-printer canonicalization rules.

Study notes:
- The main value is in clause normalization: e.g. `private(a)` printing as `private(this->a)` in member contexts.
- Compare OMP50 vs OMP51/OMP52 around `order(concurrent)` vs `order(reproducible: concurrent)` and `linear(a:-5)` vs `linear(a: step(-5))`.
- The standalone `increment` and `decrement_nowait` functions are small sanity checks for plain `omp for` printing outside larger templates.
