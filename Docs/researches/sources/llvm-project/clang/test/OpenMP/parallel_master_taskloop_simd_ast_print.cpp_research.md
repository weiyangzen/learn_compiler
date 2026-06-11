# Research: sources/llvm-project/clang/test/OpenMP/parallel_master_taskloop_simd_ast_print.cpp

Source group: `group-005902-aff2e6253a13`
Grouped report: `Docs/researches/groups/group-005902-aff2e6253a13_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_master_taskloop_simd_ast_print.cpp`
Purpose: AST-printing round-trip coverage for valid `parallel master taskloop simd` pragmas across OpenMP 5.0 and 5.1, including normal compilation and PCH reuse. The file asserts that Clang prints directives back in canonical form after parsing.

Important symbols/configuration: `RUN:` lines cover `-fopenmp` and `-fopenmp-simd`, OpenMP 5.0 vs 5.1, and both direct parse and `-emit-pch`/`-include-pch` flows. `FileCheck` prefixes `CHECK`, `OMP50`, and `OMP51` verify emitted pragma text. `tmain<T, N>` and `main` exercise many clauses: `if(taskloop: ...)`, `if(parallel: ...)`, `if(simd: ...)`, `default`, `untied`, `priority`, `grainsize`, `num_tasks`, `reduction`, `task_reduction`, `allocate`, `simdlen`, `private`, `firstprivate`, `lastprivate`, `collapse`, `shared`, `final`, `mergeable`, `nogroup`, `safelen`, `aligned`, `linear`, `nontemporal`, and `order(...)`.

Dependencies: depends on Clang AST printer canonicalization and FileCheck exact-match behavior. `foo()` is only a statement target. Preprocessor guards `OMP5`/`OMP51` select spec-version-specific directives, especially `order(concurrent)` vs `order(reproducible:concurrent)`.

Integration role: this test validates front-end pretty-print stability for complex OpenMP combined directives, including clause normalization such as `linear(c:b)` printing as `linear(c: step(b))`. PCH coverage ensures pragma AST serialization/deserialization preserves the same printed form.

Risks: highly sensitive to printer formatting choices, clause ordering, whitespace normalization, and spec-version behavior. Any internal canonicalization tweak can require FileCheck updates even when semantics are unchanged. The multi-line nested-loop region is intentionally awkward and can be easy to misread during edits.

Study notes: focus on what the printer normalizes rather than raw source spelling. Good comparison points are:
- version-specific output under `OMP50` vs `OMP51`;
- clause-context printing for `if(taskloop: ...)`, `if(parallel: ...)`, `if(simd: ...)`;
- normalized clause spelling like `linear(c: step(b))`;
- PCH round-trip invariance, which makes this more than a simple parser acceptance test.
