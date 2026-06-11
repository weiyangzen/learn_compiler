# Research: sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-neoverse-n1.c

Source group: `group-005816-d35b50dc7e3a`
Grouped report: `Docs/researches/groups/group-005816-d35b50dc7e3a_research.md`

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-neoverse-n1.c`
Purpose: server-core mapping test for `-mcpu=neoverse-n1`. The visible output matches the `e1`-style baseline but adds `FEAT_SPE`, so profiling support is the key delta under test. Integration role: protects a widely used server CPU definition. Risk/study: simple enough to serve as an easy-read Neoverse baseline.
