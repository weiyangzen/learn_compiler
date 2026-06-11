# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_simd_simdlen_messages.cpp

Source group: `group-005963-f9330ef1ecf0`
Grouped report: `Docs/researches/groups/group-005963-f9330ef1ecf0_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_simd_simdlen_messages.cpp`
Purpose: despite the filename, this test targets `safelen` diagnostics on `target teams distribute parallel for simd`, across default, C++98, and C++11 modes.

Important symbols/configuration: templated `tmain<T,S,N,ST>` and plain `main` cover both dependent and non-dependent expressions. `foobool`, `S1`, and `argv[1]=2` are used to test integral-constant-expression requirements, positive-value checks, and bad type/value lookup. Preprocessor branches distinguish pre-C++11 vs C++11 diagnostic wording.

Dependencies/integration role: verifies parsing of `safelen(...)`, duplicate-clause rejection, ICE enforcement, parse recovery from malformed nested `safelen(...)`, and template-instantiation notes under `-verify`.

Risks/study notes: this test is sensitive not just to errors but to language-mode-specific wording. It is a good reference for the stricter semantics of `safelen` versus runtime-evaluated clauses like `thread_limit` or `schedule` chunk sizes.
