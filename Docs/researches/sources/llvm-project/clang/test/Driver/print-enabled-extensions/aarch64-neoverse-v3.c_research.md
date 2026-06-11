# Research: sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-neoverse-v3.c

Source group: `group-005817-92a09475cf86`
Grouped report: `Docs/researches/groups/group-005817-92a09475cf86_research.md`

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-neoverse-v3.c`
Purpose: checks the AArch64 extension table for `-mcpu=neoverse-v3`. Important expected additions include `FEAT_AMUv1p1`, `BRBE`, `ECV`, `FGT`, `HCX`, `LS64*`, `RME`, `SPEv1p2`, `WFxT`, and `XS`, making this a coverage point for Armv8.7+/virtualization/security growth. Integration role: regression guard for one of the richest server CPU presets. Risk/study note: high churn risk because this CPU aggregates many independently changing architectural features.
