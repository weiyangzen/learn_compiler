# Research: sources/llvm-project/clang/test/Driver/aix-print-search-dirs.c

Source group: `group-005804-93a01b56ec26`
Grouped report: `Docs/researches/groups/group-005804-93a01b56ec26_research.md`

## `sources/llvm-project/clang/test/Driver/aix-print-search-dirs.c`
Purpose: ensures `-print-search-dirs` on AIX includes sysrooted `/usr/lib` and `/lib` in library search output for both 32- and 64-bit targets. Integration role: user-visible reporting test rather than job construction. Risk is formatting drift in `-print-search-dirs`.
