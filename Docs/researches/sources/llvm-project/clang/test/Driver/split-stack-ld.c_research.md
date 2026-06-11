# Research: sources/llvm-project/clang/test/Driver/split-stack-ld.c

Source group: `group-005819-7170f58a472f`
Grouped report: `Docs/researches/groups/group-005819-7170f58a472f_research.md`

## `sources/llvm-project/clang/test/Driver/split-stack-ld.c`
Purpose: checks linker wrapping needed for split stacks on Linux x86/x86_64. The important emitted flag is `--wrap=pthread_create`, tying `-fsplit-stack` to runtime thread-creation interception. Risk: small but ABI/runtime critical.
