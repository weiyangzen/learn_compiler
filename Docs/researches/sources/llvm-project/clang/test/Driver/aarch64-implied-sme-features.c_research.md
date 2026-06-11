# Research: sources/llvm-project/clang/test/Driver/aarch64-implied-sme-features.c

Source group: `group-005803-e46718fd265c`
Grouped report: `Docs/researches/groups/group-005803-e46718fd265c_research.md`

## `sources/llvm-project/clang/test/Driver/aarch64-implied-sme-features.c`
Purpose: detailed test of SME feature implication, reversion, conflicts with `bf16`, and subfeature behavior (`sme-i16i64`, `sme-f64f64`, `ssve-*`, `sme2`, `sme-tmop`, `sme-mop4`). Risk/study: this is core documentation for Clang’s feature-resolution algorithm when mutually dependent AArch64 extensions are combined.
