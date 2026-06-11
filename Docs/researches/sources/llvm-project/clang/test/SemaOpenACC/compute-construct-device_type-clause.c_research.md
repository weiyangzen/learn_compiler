# Research: sources/llvm-project/clang/test/SemaOpenACC/compute-construct-device_type-clause.c

Source group: `group-006088-5d6ec0445e2a`
Grouped report: `Docs/researches/groups/group-006088-5d6ec0445e2a_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/compute-construct-device_type-clause.c`
Purpose: semantic validation for `device_type`/`dtype` syntax, directive applicability, and post-`device_type` clause-order restrictions in C. Important symbols are `uses`, macro `MACRO`, and local `Var/VarPtr`; the file exhaustively checks bad identifiers, invalid directives (`enter data`), and the whitelist of clauses allowed after `device_type`. Integration role: this is a core ordering/compatibility spec for OpenACC clause parsing. Risk/study: extremely diagnostic-heavy and likely to fail on any clause-table refactor.
