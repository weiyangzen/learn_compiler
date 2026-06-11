# Research: sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-a520.c

Source group: `group-005816-d35b50dc7e3a`
Grouped report: `Docs/researches/groups/group-005816-d35b50dc7e3a_research.md`

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-a520.c`
Purpose: updated little-core test for `-mcpu=cortex-a520`. Visible deltas from `a510` include `AMUv1p1`, `ECV`, `FGT`, `HCX`, `WFxT`, and `XS`, making it a fuller modern profile while still lacking visible `SPE`. Integration role: checks newer CPU-table inheritance. Risk/study: small architectural deltas can be easy to miss without this kind of golden file.
