# Research: sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-a75.c

Source group: `group-005816-d35b50dc7e3a`
Grouped report: `Docs/researches/groups/group-005816-d35b50dc7e3a_research.md`

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-a75.c`
Purpose: transition-generation big-core test for `-mcpu=cortex-a75`. The expected output includes DPB, DotProd, FP16, LOR/LRCPC/LSE, PAN/PAN2, RAS/RDM, UAO, and VHE, but not later SSBS or profiling features. Integration role: anchors an Armv8.2/8.4-ish midpoint in the Cortex lineage. Risk/study: compare with `a76` to see the addition of speculation controls.
