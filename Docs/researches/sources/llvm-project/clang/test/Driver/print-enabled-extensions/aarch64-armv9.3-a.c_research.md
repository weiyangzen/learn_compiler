# Research: sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-armv9.3-a.c

Source group: `group-005816-d35b50dc7e3a`
Grouped report: `Docs/researches/groups/group-005816-d35b50dc7e3a_research.md`

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-armv9.3-a.c`
Purpose: same driver surface as `armv9.2-a`, but for `-march=armv9.3-a`. Notable visible deltas are `FEAT_HBC`, `FEAT_MOPS`, and `FEAT_NMI, FEAT_GICv3_NMI`, so this file specifically guards the newer architectural aggregation. Integration role is architectural regression coverage. Risk/study: if the driver changes output formatting or if v9.3 inheritance shifts, this test will churn immediately.
