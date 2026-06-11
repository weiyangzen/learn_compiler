# Research: sources/llvm-project/clang/test/OpenMP/interchange_messages.cpp

Source group: `group-005875-75276a7bd8a6`
Grouped report: `Docs/researches/groups/group-005875-75276a7bd8a6_research.md`

## `sources/llvm-project/clang/test/OpenMP/interchange_messages.cpp`
- Purpose: negative parser/semantic test for `#pragma omp interchange`, especially the `permutation(...)` clause and required loop nest shape.
- Important configuration: `-fopenmp-version=60`, `-verify`, `-Wuninitialized`; diagnostics are part of the test contract via `expected-error`, `expected-warning`, and `expected-note`.
- Important symbols: `func()`, templated variants `templated_func`, `templated_func_value_dependent`, `templated_func_type_dependent`, plus `template_inst()` to force instantiation-time diagnostics.
- Dependencies: Clang OpenMP parsing/semantic analysis, constant-expression checking, template instantiation, and diagnostic matching infrastructure.
- Integration role: validates that `interchange` rejects malformed clause syntax, duplicate/invalid permutation indices, non-constant expressions, non-perfect nests, loop-variant bounds, incompatible surrounding directives, and non-`for` statements after the pragma.
- Risks: highly brittle to diagnostic wording and line offsets; duplicates some loop-invariance cases; template cases intentionally distinguish immediate-context vs instantiation-triggered failures.
- Study notes: the permutation bounds reflect discovered loop depth; the test also shows interaction with `omp for collapse(3)` and proves that `interchange` expects a perfectly nested `for` chain.
