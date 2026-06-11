# Research: sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-x1c.c

Source group: `group-005816-d35b50dc7e3a`
Grouped report: `Docs/researches/groups/group-005816-d35b50dc7e3a_research.md`

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-x1c.c`
Purpose: variant test for `-mcpu=cortex-x1c`. Compared with `x1`, it visibly adds `FEAT_FlagM`, `FEAT_LRCPC2`, `FEAT_LSE2`, and `FEAT_PAuth`, while retaining `SPE` and the established Armv8.x performance-core baseline. Integration role: guards a tuned/customized X1 derivative mapping. Risk/study: another example where the CPU table is not just a generation alias.
