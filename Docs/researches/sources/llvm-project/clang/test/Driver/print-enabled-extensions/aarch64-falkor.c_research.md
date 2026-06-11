# Research: sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-falkor.c

Source group: `group-005816-d35b50dc7e3a`
Grouped report: `Docs/researches/groups/group-005816-d35b50dc7e3a_research.md`

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-falkor.c`
Purpose: custom vendor core test for `-mcpu=falkor`. The expected features are modest: AES/PMULL, AdvSIMD, CRC32, FP, PMUv3, `RDM`, and SHA1/SHA256, without the wider Armv8.1+ memory/control set. Integration role: prevents silent feature inflation for Qualcomm’s older core definition. Risk/study: useful example of a sparse custom-core profile.
