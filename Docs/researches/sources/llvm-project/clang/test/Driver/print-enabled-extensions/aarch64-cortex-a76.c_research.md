# Research: sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-a76.c

Source group: `group-005816-d35b50dc7e3a`
Grouped report: `Docs/researches/groups/group-005816-d35b50dc7e3a_research.md`

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-a76.c`
Purpose: CPU mapping test for `-mcpu=cortex-a76`. It is close to `a75` but explicitly adds `FEAT_SSBS, FEAT_SSBS2`, making this a precise regression check for speculation-mitigation support. Integration role: keeps the driver’s per-core feature table honest. Risk/study: small deltas like this are where accidental table regressions often show up.
