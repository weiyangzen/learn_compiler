# Research: sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-a320.c

Source group: `group-005816-d35b50dc7e3a`
Grouped report: `Docs/researches/groups/group-005816-d35b50dc7e3a_research.md`

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-a320.c`
Purpose: CPU-name test for `-mcpu=cortex-a320`. The expected set is modern and broad, including `AMUv1p1`, `ECV`, `ETE`, `FGT`, `HCX`, `MTE`, `SVE/SVE2/SVE_BitPerm`, `WFxT`, and `XS`, but no `SPE` in the visible list. Integration role: validates Arm’s newer small-core definition in the driver tables. Risk/study: compare with `cortex-a510` and `cortex-a520` to see incremental platform feature growth.
