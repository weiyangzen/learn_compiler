# Research: sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-a720.c

Source group: `group-005816-d35b50dc7e3a`
Grouped report: `Docs/researches/groups/group-005816-d35b50dc7e3a_research.md`

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-a720.c`
Purpose: newer big-core test for `-mcpu=cortex-a720`. Visible deltas over `a715` include `AMUv1p1`, `ECV`, `FGT`, `HCX`, `SPEv1p2`, `WFxT`, and `XS`, while retaining BF16/BTI/MTE/SVE2 and other modern facilities. Integration role: validates a newer Armv9.2+/8.7+ style aggregation. Risk/study: one of the clearest CPU-to-CPU feature growth steps in this subset.
