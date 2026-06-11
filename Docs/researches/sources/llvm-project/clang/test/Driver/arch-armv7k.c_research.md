# Research: sources/llvm-project/clang/test/Driver/arch-armv7k.c

Source group: `group-005804-93a01b56ec26`
Grouped report: `Docs/researches/groups/group-005804-93a01b56ec26_research.md`

## `sources/llvm-project/clang/test/Driver/arch-armv7k.c`
Purpose: checks `armv7k` maps to `cortex-a7` and uses the expected exception model behavior, including the watchOS/thumb edge case where SJLJ remains relevant for a different arch. Integration role: targeted Apple watch architecture mapping test. Risk is small but the mixed-arch/watchOS scenario is subtle.
