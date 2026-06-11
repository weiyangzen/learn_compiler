# Research: sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-r82.c

Source group: `group-005816-d35b50dc7e3a`
Grouped report: `Docs/researches/groups/group-005816-d35b50dc7e3a_research.md`

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-r82.c`
Purpose: real-time core test for `-mcpu=cortex-r82`. The checked output is unusual: it has AdvSIMD, CRC32, many control/memory features (`CSV2_2`, `DIT`, `DPB2`, `LRCPC2`, `SEL2`, `SPECRES`, `TLBIOS/TLBIRANGE`, `TRF`) plus FP16/FPAC, but no visible AES/SHA or SVE. Integration role: guards a non-application-core profile in the same driver surface. Risk/study: especially dependent on `implicit-check-not=FEAT_` because absence of crypto/vector extensions is meaningful.
