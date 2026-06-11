# Research: sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_simd_simdlen_messages.cpp

Source group: `group-006007-1ad4271c0c2a`
Grouped report: `Docs/researches/groups/group-006007-1ad4271c0c2a_research.md`

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_simd_simdlen_messages.cpp`
- Purpose: diagnostic coverage for the `safelen(...)` clause on `teams distribute parallel for simd`, despite the filename mentioning `simdlen`; both template and non-template paths are exercised.
- Important symbols: `tmain<T,S,N,ST>` uses template parameters to force constant-expression evaluation, positivity checks, duplicate-clause errors, and instantiation notes; `foobool` is used to create non-ICE expressions.
- Configuration/dependencies: multiple `RUN:` lines span default, C++98, and C++11 modes, plus `-fopenmp` and `-fopenmp-simd`; `-verify` assertions encode parser and semantic expectations.
- Integration role: ensures Clang enforces `safelen` syntax, integral constant expression requirements, positivity, and single-occurrence rules on this combined directive.
- Risks: easy to misread because filename says `simdlen` while test body targets `safelen`; version-independent assumptions about ICE diagnostics may be brittle across language-mode changes.
- Study notes: template instantiations with `N=-1`/`ST=-2` deliberately create deferred failures; extra-token warnings (`safelen(1))`) verify pragma token recovery.
