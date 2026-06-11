# Research: sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-neoverse-512tvb.c

Source group: `group-005816-d35b50dc7e3a`
Grouped report: `Docs/researches/groups/group-005816-d35b50dc7e3a_research.md`

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-neoverse-512tvb.c`
Purpose: server-oriented CPU mapping test for `-mcpu=neoverse-512tvb`. The visible profile includes AMUv1, BF16, DPB2, FCMA/FHM/FPAC, `I8MM`, `MPAM`, `NV/NV2`, `RNG`, `SHA3/SHA512`, `SM3/SM4`, `SPE`, and `SVE`, but notably no `SVE2` in this output. Integration role: verifies a specialized Neoverse configuration rather than a generic family baseline. Risk/study: non-obvious mix of high-end scalar/crypto features with only first-generation SVE makes this file worth extra attention.
