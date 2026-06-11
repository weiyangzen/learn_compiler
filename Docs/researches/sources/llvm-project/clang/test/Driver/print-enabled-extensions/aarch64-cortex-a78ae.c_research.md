# Research: sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-a78ae.c

Source group: `group-005816-d35b50dc7e3a`
Grouped report: `Docs/researches/groups/group-005816-d35b50dc7e3a_research.md`

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-a78ae.c`
Purpose: AE variant test for `-mcpu=cortex-a78ae`. It matches `cortex-a78` in the visible prompt, including `SPE`, so it mostly validates the CPU spelling and table lookup. Integration role: regression coverage for a separate model name. Risk/study: as with other AE files, current sameness is itself informative.
