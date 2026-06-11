# Research: sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-neoverse-n3.c

Source group: `group-005816-d35b50dc7e3a`
Grouped report: `Docs/researches/groups/group-005816-d35b50dc7e3a_research.md`

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-neoverse-n3.c`
Purpose: newer server-core test for `-mcpu=neoverse-n3`. Relative to `n2`, visible additions include `AMUv1p1`, `ECV`, `FGT`, `HCX`, `RNG`, `SPE`, `SPEv1p2`, `WFxT`, and `XS`, on top of the already broad SVE2/MTE/BF16 baseline. Integration role: validates a newer Neoverse feature aggregation in the driver. Risk/study: strong end-state comparison target for understanding how modern server profiles grow from `n1` through `n3`.
