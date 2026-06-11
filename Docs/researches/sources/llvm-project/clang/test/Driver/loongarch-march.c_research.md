# Research: sources/llvm-project/clang/test/Driver/loongarch-march.c

Source group: `group-005811-928a22654cff`
Grouped report: `Docs/researches/groups/group-005811-928a22654cff_research.md`

## `sources/llvm-project/clang/test/Driver/loongarch-march.c`
Purpose: broad LoongArch CPU/ISA feature mapping test that checks both `-###` cc1 arguments and emitted LLVM IR for several architecture names (`la32v1.0`, `la32rv1.0`, `loongarch64`, `la464`, `la64v1.0`, `la64v1.1`, `la664`). Important symbols are `-target-cpu`, ordered `-target-feature` flags, `-target-abi`, and IR attribute strings; integration role is the main contract between `-march` spelling and enabled backend features. Study note: this is the most informative LoongArch feature-derivation test in the set.
