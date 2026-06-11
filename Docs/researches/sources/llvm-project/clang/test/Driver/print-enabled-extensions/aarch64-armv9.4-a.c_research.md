# Research: sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-armv9.4-a.c

Source group: `group-005816-d35b50dc7e3a`
Grouped report: `Docs/researches/groups/group-005816-d35b50dc7e3a_research.md`

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-armv9.4-a.c`
Purpose: golden output for `-march=armv9.4-a`. Important added symbols over the earlier files are `FEAT_CHK`, `FEAT_CLRBHB`, `FEAT_CSSC`, `FEAT_PRFMSLC`, `FEAT_RASv2`, `FEAT_SPECRES2`, and `FEAT_SVE2p1`; dependencies remain lit + `FileCheck` strict whitespace/negative matching. Integration role: confirms the driver’s architecture profile table includes newer Armv8.9-A and v9.4-derived features. Risk/study: high sensitivity to renamed feature descriptions and to inheritance edits in the target database.
