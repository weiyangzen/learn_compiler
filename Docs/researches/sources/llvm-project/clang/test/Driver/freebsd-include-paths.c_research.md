# Research: sources/llvm-project/clang/test/Driver/freebsd-include-paths.c

Source group: `group-005809-9339364a6619`
Grouped report: `Docs/researches/groups/group-005809-9339364a6619_research.md`

## `sources/llvm-project/clang/test/Driver/freebsd-include-paths.c`
FreeBSD toolchain include-path test for C and C++ modes. It checks that cc1 receives the resource include dir, `/usr/include`, and `/usr/include/c++/v1` in the expected slots; this integrates target toolchain discovery with header search ordering.
