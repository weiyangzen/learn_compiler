# Research: sources/llvm-project/clang/test/Driver/aarch64-a64fx.c

Source group: `group-005803-e46718fd265c`
Grouped report: `Docs/researches/groups/group-005803-e46718fd265c_research.md`

## `sources/llvm-project/clang/test/Driver/aarch64-a64fx.c`
Purpose: CPU-name driver test ensuring `-mcpu=a64fx` selects that CPU while `-mtune=a64fx` leaves target CPU `generic`. Integration covers both `aarch64` and `arm64` spellings. Risk/study: representative pattern for many later AArch64 CPU tests.
