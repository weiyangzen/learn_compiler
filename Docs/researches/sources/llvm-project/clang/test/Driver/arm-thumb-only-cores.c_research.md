# Research: sources/llvm-project/clang/test/Driver/arm-thumb-only-cores.c

Source group: `group-005805-ac50b339b52f`
Grouped report: `Docs/researches/groups/group-005805-ac50b339b52f_research.md`

## `sources/llvm-project/clang/test/Driver/arm-thumb-only-cores.c`
Purpose: verifies that Thumb-only CPUs/architectures like `cortex-m0` and `armv7m` reject ARM mode requests and still default to Thumb even with `arm` triples. Integration role: guards execution-mode legality checks.
