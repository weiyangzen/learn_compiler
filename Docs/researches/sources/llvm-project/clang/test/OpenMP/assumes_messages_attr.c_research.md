# Research: sources/llvm-project/clang/test/OpenMP/assumes_messages_attr.c

Source group: `group-005843-0124c125f944`
Grouped report: `Docs/researches/groups/group-005843-0124c125f944_research.md`

## `sources/llvm-project/clang/test/OpenMP/assumes_messages_attr.c`
- Purpose: mirrors the previous diagnostics coverage, but through C23-style `[[omp::directive(...)]]` syntax instead of pragmas.
- Configuration: same dual-mode `-verify` runs as the pragma test, but no explicit `-fopenmp-version=60` flag is shown.
- Important symbols: attribute forms `[[omp::directive(assumes ...)]]`, `begin assumes`, `end assumes`; same malformed clause matrix as the pragma test.
- Dependencies: OpenMP attribute parsing frontend, shared assume-clause diagnostics, and attribute-to-directive normalization.
- Integration role: ensures attribute syntax shares the same acceptance and recovery behavior as pragma syntax.
- Risks: parity bugs between attribute and pragma implementations would surface here; because the file is diagnostic-only, it does not cover later AST/codegen stages.
- Study notes: useful for comparing exact wording between directive spellings; the expected diagnostics intentionally remain pragma-oriented.
