# Research: sources/llvm-project/clang/test/Driver/linux-per-target-runtime-dir.c

Source group: `group-005811-928a22654cff`
Grouped report: `Docs/researches/groups/group-005811-928a22654cff_research.md`

## `sources/llvm-project/clang/test/Driver/linux-per-target-runtime-dir.c`
Purpose: tests per-target runtime directory lookup for libc++ and compiler-rt artifacts, especially versioned Android target directories. Important checks are `-L` paths relative to per-target resource dirs and `-print-file-name`/`-print-libgcc-file-name` outputs for `libc++.so` and `libclang_rt.builtins.a`; integration role is runtime artifact discovery when resources are split by target. Study note: Android API bucketing behavior is explicitly encoded here.
