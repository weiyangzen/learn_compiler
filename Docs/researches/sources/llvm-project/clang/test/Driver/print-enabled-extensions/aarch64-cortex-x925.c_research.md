# Research: sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-x925.c

Source group: `group-005816-d35b50dc7e3a`
Grouped report: `Docs/researches/groups/group-005816-d35b50dc7e3a_research.md`

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-x925.c`
Purpose: CPU-name test for `-mcpu=cortex-x925`. The checked output is identical here to `cortex-x4`, including `AMUv1p1`, `ECV`, `FGT`, `HCX`, `SPEv1p2`, `WFxT`, and `XS`, so the main job is protecting the new name entry. Integration role: regression coverage for CPU recognition and feature printing. Risk/study: if this model later gains unique extensions, the clone will become a delta file.
