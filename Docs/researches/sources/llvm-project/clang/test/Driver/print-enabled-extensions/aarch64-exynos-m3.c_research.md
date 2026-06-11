# Research: sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-exynos-m3.c

Source group: `group-005816-d35b50dc7e3a`
Grouped report: `Docs/researches/groups/group-005816-d35b50dc7e3a_research.md`

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-exynos-m3.c`
Purpose: vendor CPU mapping test for `-mcpu=exynos-m3`. The visible feature set is minimal and classic: AES/PMULL, AdvSIMD, CRC32, FP, PMUv3, and SHA1/SHA256. Integration role: ensures older Samsung core mappings stay conservative. Risk/study: absence of later Armv8.1+ features is the main contract.
