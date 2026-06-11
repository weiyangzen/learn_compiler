# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_simd_map_messages.cpp

Source group: `group-005961-53ab47e21967`
Grouped report: `Docs/researches/groups/group-005961-53ab47e21967_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_simd_map_messages.cpp`
- Purpose: negative and versioned coverage for `map` clause parsing/semantics on `target teams distribute parallel for simd`, including OpenMP 4.5/5.0/5.1/5.2 differences.
- Configuration: `// RUN:` matrix uses `-fno-openmp-extensions`, `-ferror-limit 100`, and verify prefixes `lt50`, `ge50`, `lt51`, `ge51`, `omp52` for version-gated diagnostics under both `-fopenmp` and `-fopenmp-simd`.
- Important symbols: helper classes `S1`..`S5`, threadprivate `h`, typedef `from`, template `tmain<T,I>`, locals named `to`, `tofrom`, `always` to stress keyword-vs-identifier parsing, references/pointers/array sections via `j`, `k`, `l`, `da`, and nested `target data` regions.
- Coverage focus: malformed `map(...)` syntax, invalid map types/modifiers, incomplete types, non-addressable expressions, array-section bounds, duplicate mapping and pointer-vs-section conflicts, threadprivate bans, and `delete`/`release` disallowance for this directive.
- Dependencies: relies on Clang’s map-clause parser, array-section semantics, data-mapping conflict tracking across current/enclosing constructs, and version-aware modifier acceptance (`present` in 5.1+, modifier comma rules in 5.2).
- Integration role: broad regression suite for data-mapping semantics on this composite target directive, especially interaction between target mapping rules and combined-loop constructs.
- Risks: high maintenance cost due to dense multi-error lines and spec-version branching; tests intentionally stress ambiguous tokens like `to`, `from`, `always`.
- Study notes: useful for seeing how Clang separates “map type,” “map type modifier,” and “mappable expression,” and how older OpenMP versions reject newer mapping forms.
