# Research: sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-thunderx.c

Source group: `group-005817-92a09475cf86`
Grouped report: `Docs/researches/groups/group-005817-92a09475cf86_research.md`

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-thunderx.c`
Purpose: simple litmus test for the very small feature set of `-mcpu=thunderx`. It checks only `AES/PMULL`, `AdvSIMD`, `CRC32`, `FP`, `PMUv3`, and `SHA1/SHA256`, so this is effectively a low-feature baseline. Integration role: regression point for older Cavium CPU modeling. Risk/study note: even small output format changes matter because the test is intentionally minimal.
