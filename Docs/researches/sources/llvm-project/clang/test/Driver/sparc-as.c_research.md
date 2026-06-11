# Research: sources/llvm-project/clang/test/Driver/sparc-as.c

Source group: `group-005819-7170f58a472f`
Grouped report: `Docs/researches/groups/group-005819-7170f58a472f_research.md`

## `sources/llvm-project/clang/test/Driver/sparc-as.c`
Purpose: tests default integrated-assembler use on SPARC Linux plus external assembler argument mapping on NetBSD for many `-mcpu` aliases. Important outputs are absence/presence of `-no-integrated-as` and external `as` ISA flags like `-Av8`, `-Aleon`, `-Av8plusd`; integration role is target CPU alias normalization across driver and assembler. Risk: large alias tables are easy to regress when backend CPU names evolve.
