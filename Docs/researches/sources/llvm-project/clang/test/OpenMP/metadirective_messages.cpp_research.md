# Research: sources/llvm-project/clang/test/OpenMP/metadirective_messages.cpp

Source group: `group-005882-187eb2fa08b6`
Grouped report: `Docs/researches/groups/group-005882-187eb2fa08b6_research.md`

## `sources/llvm-project/clang/test/OpenMP/metadirective_messages.cpp`
- Purpose: negative diagnostic test for malformed `omp metadirective` syntax and OpenMP-version-specific `default` vs `otherwise` handling.
- Important symbols/config: split by `_OPENMP >= 202111`; cases cover empty pragma, empty `when()`, malformed context sets/selectors, missing `:`, invalid directive names, unsupported ISA warnings, deprecated `default` warning in 5.2, and invalid `otherwise` usage pre-5.2. Namespace `GH139665` adds regression cases for empty metadirective and stray clause-like tokens.
- Dependencies/integration/risk: depends heavily on exact diagnostic wording and version gating. Useful primary reference for parser recovery expectations and spec transition from `default` to `otherwise`.
