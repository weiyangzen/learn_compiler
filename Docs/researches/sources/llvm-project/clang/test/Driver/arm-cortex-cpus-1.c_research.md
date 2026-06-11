# Research: sources/llvm-project/clang/test/Driver/arm-cortex-cpus-1.c

Source group: `group-005805-ac50b339b52f`
Grouped report: `Docs/researches/groups/group-005805-ac50b339b52f_research.md`

## `sources/llvm-project/clang/test/Driver/arm-cortex-cpus-1.c`
Purpose: exhaustive ARM driver regression coverage for how `-target`, `-march`, `-mcpu=generic`, `-mthumb`, and endianness map to `-triple` and default `-target-cpu` across ARMv4T through ARMv9.7. Dependencies: `%clang -###` and `FileCheck`; integration role: guards triple canonicalization and default CPU selection in the ARM driver; risks/study: the file is intentionally huge, split for runtime, contains multiple `FIXME`-disabled cases and broad regexes that will break if triple spelling or default CPU policy changes.
