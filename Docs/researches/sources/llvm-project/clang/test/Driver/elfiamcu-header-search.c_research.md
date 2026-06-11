# Research: sources/llvm-project/clang/test/Driver/elfiamcu-header-search.c

Source group: `group-005808-5c9bf688d676`
Grouped report: `Docs/researches/groups/group-005808-5c9bf688d676_research.md`

## `sources/llvm-project/clang/test/Driver/elfiamcu-header-search.c`
Purpose: ensures `elfiamcu` target does not search host `/usr/include` or `/usr/local/include`. Role: bare-metal header isolation guard. Risk: host contamination in cross builds.
