# Research: sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-x4.c

Source group: `group-005816-d35b50dc7e3a`
Grouped report: `Docs/researches/groups/group-005816-d35b50dc7e3a_research.md`

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-x4.c`
Purpose: newer performance-core test for `-mcpu=cortex-x4`. Visible additions over `x3` include `AMUv1p1`, `ECV`, `FGT`, `HCX`, `SPEv1p2`, `WFxT`, and `XS`, while keeping the BF16/BTI/MTE/SVE2 modern baseline. Integration role: validates a newer high-end Arm core profile in the driver tables. Risk/study: compare directly with `x925`, which is identical in this prompt.
