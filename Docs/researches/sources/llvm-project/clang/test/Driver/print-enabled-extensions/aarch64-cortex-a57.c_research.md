# Research: sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-a57.c

Source group: `group-005816-d35b50dc7e3a`
Grouped report: `Docs/researches/groups/group-005816-d35b50dc7e3a_research.md`

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-a57.c`
Purpose: CPU mapping regression test for `-mcpu=cortex-a57`. The output is the same minimal crypto/FP/PMU baseline seen in several older cores, confirming no later Armv8.1+ features are printed here. Integration role: protects a historically important big-core mapping. Risk/study: useful as a contrast against later `a75+` files.
