# Research: sources/llvm-project/clang/test/Driver/mips-mabs-warning.c

Source group: `group-005813-3ac6d15fb631`
Grouped report: `Docs/researches/groups/group-005813-3ac6d15fb631_research.md`

## `sources/llvm-project/clang/test/Driver/mips-mabs-warning.c`
- Purpose: validates warnings for unsupported `-mabs=` selections on incompatible MIPS CPUs.
- Important symbols/configuration: `REQUIRES: mips-registered-target`; `-mabs=2008` is rejected for `mips32`, and `-mabs=legacy` for `mips32r6`, both under `-Wunsupported-abs`.
- Dependencies: target registration plus driver/frontend diagnostics.
- Integration role: ensures architecture-sensitive absolute-addressing mode validation remains user-visible and specific.
- Risks: only two warning cases are covered; no positive acceptance tests for supported combinations.
- Study notes: the constraints imply an architectural split where older MIPS lacks 2008 mode and R6 lacks legacy mode.
