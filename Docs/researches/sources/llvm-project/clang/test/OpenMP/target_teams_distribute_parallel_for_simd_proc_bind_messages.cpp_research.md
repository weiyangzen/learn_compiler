# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_simd_proc_bind_messages.cpp

Source group: `group-005962-3c631a79af9a`
Grouped report: `Docs/researches/groups/group-005962-3c631a79af9a_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_simd_proc_bind_messages.cpp`
- Purpose: Diagnostic coverage for `proc_bind(...)` syntax and allowed values on the same composite directive, across OpenMP 5.0 and 5.1 semantics.
- Important symbols/config: `-verify=expected,omp50` and `-verify=expected,omp51` differentiate accepted identifiers. The template `tmain` and non-template `main` duplicate the same cases to ensure template instantiation does not change diagnostics.
- Dependencies: OpenMP parser/Sema version gating for `proc_bind`, duplicate-clause detection, and directive clause legality checks.
- Integration role: Verifies missing-parenthesis errors, empty-argument errors, duplicate `proc_bind` rejection, and version-specific token sets: OpenMP 5.0 allows `master|close|spread`, while 5.1 also allows `primary`.
- Risks: Mostly diagnostic-string brittle. There is no `primary` success case, only the versioned error text, so acceptance of the new spelling is checked indirectly.
- Study notes: The accepted cases are `proc_bind(master)` and `proc_bind(spread)` nested under an outer `parallel proc_bind(close)` to ensure inner composite directives still parse their own `proc_bind`.
