# Research: sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-saphira.c

Source group: `group-005817-92a09475cf86`
Grouped report: `Docs/researches/groups/group-005817-92a09475cf86_research.md`

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-saphira.c`
Purpose: validates a relatively compact feature set for `-mcpu=saphira`. Important checks are legacy Armv8.x server features such as `AES/PMULL`, `AdvSIMD`, `CCIDX`, `DPB`, `DotProd`, `LSE2`, `MPAM`, `NV/NV2`, `PAuth`, `RAS`, `SPE`, and `VHE`. Integration role: baseline coverage for an older/leaner AArch64 CPU profile. Risk/study note: because the list is short, any accidental feature enablement is easy to catch via the implicit negative check.
