# Research: sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-a78c.c

Source group: `group-005816-d35b50dc7e3a`
Grouped report: `Docs/researches/groups/group-005816-d35b50dc7e3a_research.md`

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-a78c.c`
Purpose: specialized CPU mapping test for `-mcpu=cortex-a78c`. Notable features beyond the older `a78`-class baseline are `FEAT_FlagM`, `FEAT_LRCPC2`, `FEAT_LSE2`, and `FEAT_PAuth`, producing a non-monotonic, CPU-specific combination. Integration role: proves the driver handles customized feature mixes, not just simple generation inheritance. Risk/study: one of the more interesting files because the deltas are selective rather than purely additive-by-generation.
