# Research: sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-a72.c

Source group: `group-005816-d35b50dc7e3a`
Grouped report: `Docs/researches/groups/group-005816-d35b50dc7e3a_research.md`

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-a72.c`
Purpose: old-generation big-core golden file for `-mcpu=cortex-a72`. The expected output is minimal: AES/PMULL, AdvSIMD, CRC32, FP, PMUv3, and SHA1/SHA256. Integration role: keeps older Cortex-A big cores from accidentally inheriting new features. Risk/study: mostly an omission test.
