# Research: sources/llvm-project/clang/test/OpenMP/teams_distribute_simd_safelen_messages.cpp

Source group: `group-006012-47c974ceee24`
Grouped report: `Docs/researches/groups/group-006012-47c974ceee24_research.md`

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_simd_safelen_messages.cpp`
Purpose: negative coverage for `safelen(...)` on `#pragma omp teams distribute simd`, validating syntax, constant-expression requirements, positivity, duplication rules, and template-instantiation behavior.

Important symbols/configuration: `// RUN:` lines exercise both full OpenMP and SIMD-only modes under multiple C++ standards. `tmain<T,S,N,ST>()` generates type- and value-dependent clause arguments so the verifier can distinguish parse errors from semantic failures. Cases cover missing parentheses, empty clauses, non-ICE arguments (`argc`, `foobool(argc)`), non-values (`S`), malformed expressions (`argv[1]=2`), duplicate `safelen` clauses, negative values, and a valid dependent expression `((ST > 0) ? 1 + ST : 2)`. `main()` duplicates the matrix with concrete types and forces template instantiations.

Dependencies: depends on Clang’s OpenMP parser, constant-expression evaluator, C++ standard-mode differences for ICE diagnostics, and verifier matching of template-instantiation notes.

Integration role: regression coverage for the `safelen` clause implementation on the composite offload/vectorization directive, ensuring parser recovery and semantic validation remain stable.

Risks: several diagnostics depend on exact ICE wording, which can vary by C++ mode. The test intentionally exercises parser recovery with malformed nested text (`safelen(safelen(...)`), so unrelated parser changes may shift note locations.

Study notes: the valid/invalid split is mostly semantic, not runtime. Watch the distinction between “integral constant expression” errors and “strictly positive integer value” errors: `N`/`ST` show that a constant can still be rejected for sign/value. The last malformed pragma also confirms that bad clause parsing still enforces the “must be a for loop” structural rule.
