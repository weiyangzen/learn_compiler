# Research: sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-a73.c

Source group: `group-005816-d35b50dc7e3a`
Grouped report: `Docs/researches/groups/group-005816-d35b50dc7e3a_research.md`

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-a73.c`
Purpose: classic CPU mapping test for `-mcpu=cortex-a73`. The checked set is the same minimal crypto/FP/PMU baseline seen in other older Cortex-A files. Integration role: protects legacy CPU naming and feature expectations. Risk/study: almost entirely about ensuring absent features stay absent.
