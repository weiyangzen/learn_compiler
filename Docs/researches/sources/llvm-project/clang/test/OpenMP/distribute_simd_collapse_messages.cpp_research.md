# Research: sources/llvm-project/clang/test/OpenMP/distribute_simd_collapse_messages.cpp

Source group: `group-005864-e498ae532416`
Grouped report: `Docs/researches/groups/group-005864-e498ae532416_research.md`

## `sources/llvm-project/clang/test/OpenMP/distribute_simd_collapse_messages.cpp`
- Purpose: negative `clang -verify` coverage for `#pragma omp distribute simd collapse(...)` parsing and semantic checks, exercised under `-fopenmp` and `-fopenmp-simd` for default, C++98, and C++11 modes.
- Important symbols/configuration: `foo()`, `foobool(int)`, forward-declared `S1`, template `tmain<T,S,N,ST>`, and `main`. The template is used to force both dependent and instantiated diagnostics for `collapse` arguments and loop-nest counts.
- Dependencies: Clang’s OpenMP parser/sema, `-verify` expected diagnostics, template instantiation notes, and language-mode-dependent constant-expression rules.
- Integration role: regression test for malformed `collapse` syntax, empty/missing expressions, non-constant expressions, non-positive values, duplicate `collapse` clauses, non-value type names (`S`, `S1`), extra pragma tokens, and the rule that the collapsed depth must match the actual number of following `for` loops.
- Risks: highly diagnostic-string-sensitive; some cases intentionally depend on instantiation (`ST`, `N`) and on older-vs-newer C++ rules for invalid integral constant expressions.
- Study notes: the file checks both clause validation and downstream structural errors. `collapse(2)`/`collapse(4)` intentionally trigger “expected N for loops” errors, and the nested `target` + `teams` stack ensures this is the combined `distribute simd` path, not plain `simd`.
