# Research: sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-kryo.c

Source group: `group-005816-d35b50dc7e3a`
Grouped report: `Docs/researches/groups/group-005816-d35b50dc7e3a_research.md`

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-kryo.c`
Purpose: vendor CPU mapping test for `-mcpu=kryo`. The expected set is minimal and familiar: AES/PMULL, AdvSIMD, CRC32, FP, PMUv3, and SHA1/SHA256. Integration role: ensures this name remains accepted and conservative. Risk/study: mostly valuable as a lookup/alias regression test.
