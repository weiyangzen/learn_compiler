# Research: sources/llvm-project/clang/test/Driver/sparcv9-as.c

Source group: `group-005819-7170f58a472f`
Grouped report: `Docs/researches/groups/group-005819-7170f58a472f_research.md`

## `sources/llvm-project/clang/test/Driver/sparcv9-as.c`
Purpose: like `sparc-as.c`, but for 64-bit `sparcv9` targets and NetBSD external assembler mode. Important outputs are default IAS behavior, external `as` flags like `-Av9b`/`-Av9d`, and rejection of 32-bit-only CPUs with `error: unknown target CPU`. Risk: protects 64-bit-only CPU validation and correct assembler ISA level selection.
