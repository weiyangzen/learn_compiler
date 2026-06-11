# Research: sources/llvm-project/clang/include/clang/Basic/OpenACCClauses.def

Source group: `group-004792-9dcd89835d6b`
Grouped report: `Docs/researches/groups/group-004792-9dcd89835d6b_research.md`

## `sources/llvm-project/clang/include/clang/Basic/OpenACCClauses.def`
- X-macro list of implemented OpenACC clauses plus aliases.
- Important content:
  - `VISIT_CLAUSE(...)` entries cover canonical clause names.
  - `CLAUSE_ALIAS(alias, canonical, deprecated)` captures spellings like `PCopy`, `PresentOrCopy`, `DType`.
- Dependencies/configuration:
  - Requires caller-defined `VISIT_CLAUSE`; optional `CLAUSE_ALIAS`.
- Integration role:
  - Single source for generating clause visitors, parsers, name tables, and alias metadata.
- Risks:
  - Alias deprecation status is data here; diagnostics and parser behavior will mirror this file.
- Study notes:
  - Compare directly with `OpenACCClauseKind` in `OpenACCKinds.h`; that header preserves aliases as separate enum values for diagnostics.
