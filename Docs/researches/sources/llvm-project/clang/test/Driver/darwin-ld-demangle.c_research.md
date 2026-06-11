# Research: sources/llvm-project/clang/test/Driver/darwin-ld-demangle.c

Source group: `group-005808-5c9bf688d676`
Grouped report: `Docs/researches/groups/group-005808-5c9bf688d676_research.md`

## `sources/llvm-project/clang/test/Driver/darwin-ld-demangle.c`
Purpose: ensures Darwin passes `-demangle` to sufficiently new host linkers. It is a minimal host-version behavior pin. Risk: host linker version detection changes can silently break symbol presentation.
