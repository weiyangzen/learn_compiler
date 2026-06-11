# Research: sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-a715.c

Source group: `group-005816-d35b50dc7e3a`
Grouped report: `Docs/researches/groups/group-005816-d35b50dc7e3a_research.md`

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-a715.c`
Purpose: successor big-core test for `-mcpu=cortex-a715`. Relative to `a710`, the visible standout is `FEAT_SPE`, while the rest of the BF16/BTI/MTE/SVE2-heavy profile remains similar. Integration role: guards the addition of statistical profiling support in this CPU definition. Risk/study: good single-delta comparison against `a710`.
