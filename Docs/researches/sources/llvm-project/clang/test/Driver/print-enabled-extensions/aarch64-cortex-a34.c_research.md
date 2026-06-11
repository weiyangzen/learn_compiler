# Research: sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-a34.c

Source group: `group-005816-d35b50dc7e3a`
Grouped report: `Docs/researches/groups/group-005816-d35b50dc7e3a_research.md`

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-a34.c`
Purpose: minimal CPU mapping test for `-mcpu=cortex-a34`. Only AES/PMULL, AdvSIMD, CRC32, FP, PMUv3, and SHA1/SHA256 are expected, making it a compact sanity check for an older baseline core. Integration role: prevents feature creep in older Cortex mappings. Risk/study: almost all value is in the omissions.
