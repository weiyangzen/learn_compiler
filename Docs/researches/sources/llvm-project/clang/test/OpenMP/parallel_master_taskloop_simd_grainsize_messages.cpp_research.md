# Research: sources/llvm-project/clang/test/OpenMP/parallel_master_taskloop_simd_grainsize_messages.cpp

Source group: `group-005903-e9d223d7512c`
Grouped report: `Docs/researches/groups/group-005903-e9d223d7512c_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_master_taskloop_simd_grainsize_messages.cpp`
- Purpose: negative test for `grainsize(...)` on `parallel master taskloop simd`, checking parsing, expression validity, positivity requirements, duplicate-clause rejection, and mutual exclusion with `num_tasks`.
- Important symbols/configuration: `tmain<T,S>` and `main` supply both templated and concrete paths; `foobool`, `z`, `argv`, `S1`, and template parameter `S` produce accepted scalar expressions and expected failures. `RUN:` lines cover OpenMP default behavior and explicit `-fopenmp-version=51`, plus SIMD-only mode.
- Dependencies: Clang `-verify`, OpenMP clause semantics for `grainsize` and `num_tasks`, including the rule that only one of those clauses may appear on the same directive.
- Integration role: protects a taskloop-specific scheduling control on the combined directive, especially around strict positivity and clause exclusivity semantics.
- Risks covered: parser recovery for missing parens/tokens, lookup errors for type names used as values, rejecting `0`/`-1`, and ensuring the front end preserves the OpenMP rule that `grainsize` and `num_tasks` are mutually exclusive.
- Study notes: this file is structurally parallel to `final_messages.cpp`, but adds taskloop-specific numeric validation and the `num_tasks` exclusivity check, which is the key semantic difference.
