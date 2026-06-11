# Research: sources/llvm-project/clang/test/Driver/aix-rpath.c

Source group: `group-005804-93a01b56ec26`
Grouped report: `Docs/researches/groups/group-005804-93a01b56ec26_research.md`

## `sources/llvm-project/clang/test/Driver/aix-rpath.c`
Purpose: validates AIX `-rpath` synthesis into `-blibpath`, “last one wins” behavior with explicit `-blibpath`, and hard errors when `-rpath` is combined with `-bnolibpath` or explicit `-blibpath` in direct, `-Wl,`, or `-Xlinker` forms. Integration role: important argument-conflict logic coverage for AIX linker emulation. Study note: the checks are string-level and sensitive to exact merged path formatting.
