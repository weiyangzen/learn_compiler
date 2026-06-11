# Research: sources/llvm-project/clang/test/SemaCXX/concept-crash-on-diagnostic.cpp

Source group: `group-006065-47ac60c9e041`
Grouped report: `Docs/researches/groups/group-006065-47ac60c9e041_research.md`

## `sources/llvm-project/clang/test/SemaCXX/concept-crash-on-diagnostic.cpp`
- Purpose: crash-resilience and diagnostic quality test for malformed/ill-formed C++20 concepts and requires-expressions, run both with normal evaluation and `-fexperimental-new-constant-interpreter`.
- Important symbols/config/deps: `is_convertible_v` intentionally references missing `::value`; `convertible_to`, constrained `compare`, and issue namespaces `GH131530`, `GH138820`, `GH138823`; relies on `#1`/`#5` source labels plus `expected-note` chains to verify diagnostic backtraces. Integration role/risk/study: exercises constraint substitution, access control inside concepts, parser recovery for broken requires bodies, and pack-expansion diagnostics; high value for ensuring Sema reports layered concept failures instead of crashing or emitting unstable note stacks.
