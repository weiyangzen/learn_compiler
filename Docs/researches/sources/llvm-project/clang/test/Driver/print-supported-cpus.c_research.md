# Research: sources/llvm-project/clang/test/Driver/print-supported-cpus.c

Source group: `group-005817-92a09475cf86`
Grouped report: `Docs/researches/groups/group-005817-92a09475cf86_research.md`

## `sources/llvm-project/clang/test/Driver/print-supported-cpus.c`
Purpose: checks `--print-supported-cpus`, `-mcpu=help`, and `-mtune=help` on x86 and ARM. Important expectations are target banners, sample CPU names (`corei7`, `cortex-a73`, `cortex-a75`), and no “argument unused” warning for the help aliases. Integration role: validates multiple entry points to the same CPU-listing facility. Risk/study note: only spot-checks representative CPUs, not exhaustive lists.
