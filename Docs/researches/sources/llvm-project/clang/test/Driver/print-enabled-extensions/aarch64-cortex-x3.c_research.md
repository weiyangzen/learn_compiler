# Research: sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-x3.c

Source group: `group-005816-d35b50dc7e3a`
Grouped report: `Docs/researches/groups/group-005816-d35b50dc7e3a_research.md`

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-x3.c`
Purpose: performance-core test for `-mcpu=cortex-x3`. It largely matches `x2` but explicitly includes `FEAT_SPE`, making profiling support the key visible delta. Integration role: guards a small but important per-core feature addition. Risk/study: single-delta comparison against `x2` is straightforward and valuable.
