# Research: sources/llvm-project/clang/test/Driver/unsupported-option.c

Source group: `group-005820-c027e19d7699`
Grouped report: `Docs/researches/groups/group-005820-c027e19d7699_research.md`

## `sources/llvm-project/clang/test/Driver/unsupported-option.c`
Mixed negative test for unknown options, did-you-mean suggestions, cc1-only option forwarding hints, and target-specific unsupported flags on AIX, x86, and AArch64. Important cases include `-mlong-double-128`, sample profiling on AIX, `-mhtm`, and `-mfpu=` with `-Qunused-arguments`. Good study file for how Clang distinguishes “unknown” from “unsupported for target.”
