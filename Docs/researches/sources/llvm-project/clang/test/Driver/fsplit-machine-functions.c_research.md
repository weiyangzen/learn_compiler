# Research: sources/llvm-project/clang/test/Driver/fsplit-machine-functions.c

Source group: `group-005810-c31c1f5104f5`
Grouped report: `Docs/researches/groups/group-005810-c31c1f5104f5_research.md`

## `sources/llvm-project/clang/test/Driver/fsplit-machine-functions.c`
Purpose: checks `-fsplit-machine-functions` gating and forwarding. It requires profile-use for normal compilation, emits LTO plugin opts under `-flto`, supports explicit disablement, and rejects unsupported targets such as `arm-unknown-linux`. Dependencies include `llvm-profdata merge` and an input `.proftext`. Risk/study note: behavior splits between cc1 and linker-plugin paths, so failures may come from different layers.
