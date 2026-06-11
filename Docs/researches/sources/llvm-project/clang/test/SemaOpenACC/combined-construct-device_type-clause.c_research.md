# Research: sources/llvm-project/clang/test/SemaOpenACC/combined-construct-device_type-clause.c

Source group: `group-006087-918c5576f2c6`
Grouped report: `Docs/researches/groups/group-006087-918c5576f2c6_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/combined-construct-device_type-clause.c`
Purpose: semantic `-verify` coverage for legal and illegal `device_type`/`dtype` usage on combined constructs in C. Important symbols/config: `MACRO`, `uses()`, many `expected-error`/`expected-note` annotations, and clause-order comments documenting what may legally follow `device_type`. Dependencies/integration: drives parser/Sema rules for identifier-only device names, clause appertainment per construct kind, and per-`device_type` region duplicate/conflict handling. Risks/study notes: broad matrix test with many near-duplicate cases, so diagnostics are sensitive to wording and clause-order policy changes; especially useful for studying post-`device_type` clause restrictions.
