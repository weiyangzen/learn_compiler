# Research: sources/llvm-project/clang/test/Driver/linux-default-pie.c

Source group: `group-005811-928a22654cff`
Grouped report: `Docs/researches/groups/group-005811-928a22654cff_research.md`

## `sources/llvm-project/clang/test/Driver/linux-default-pie.c`
Purpose: checks the build-time feature `default-pie-on-linux` makes plain Linux links default to PIE. Important checks are cc1 PIC flags and final linker `-pie`; integration role is configuration-driven default policy rather than user-specified behavior. Risk: gated by `REQUIRES`, so it only runs in builds with that default enabled.
