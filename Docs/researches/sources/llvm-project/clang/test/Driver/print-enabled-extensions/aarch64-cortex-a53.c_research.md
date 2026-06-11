# Research: sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-a53.c

Source group: `group-005816-d35b50dc7e3a`
Grouped report: `Docs/researches/groups/group-005816-d35b50dc7e3a_research.md`

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-a53.c`
Purpose: classic baseline CPU mapping for `-mcpu=cortex-a53`. Checked symbols are only AES/PMULL, AdvSIMD, CRC32, FP, PMUv3, and SHA1/SHA256. Integration role: sanity coverage for an early Cortex-A core. Risk/study: a good reminder that the driver’s feature printer is intentionally conservative for old CPUs.
