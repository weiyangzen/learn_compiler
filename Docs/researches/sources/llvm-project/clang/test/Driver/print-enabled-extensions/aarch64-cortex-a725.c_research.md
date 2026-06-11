# Research: sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-a725.c

Source group: `group-005816-d35b50dc7e3a`
Grouped report: `Docs/researches/groups/group-005816-d35b50dc7e3a_research.md`

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-a725.c`
Purpose: CPU mapping test for `-mcpu=cortex-a725`. In this prompt it is feature-identical to `cortex-a720`, including `AMUv1p1`, `ECV`, `FGT`, `HCX`, `SPEv1p2`, `WFxT`, and `XS`, so the main value is protecting the newer CPU-name entry. Integration role: ensures the driver recognizes the model and prints the expected modern feature set. Risk/study: if the real hardware model is later differentiated, this file will need a delta rather than a clone.
