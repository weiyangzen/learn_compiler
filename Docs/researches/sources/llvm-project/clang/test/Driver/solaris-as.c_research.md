# Research: sources/llvm-project/clang/test/Driver/solaris-as.c

Source group: `group-005819-7170f58a472f`
Grouped report: `Docs/researches/groups/group-005819-7170f58a472f_research.md`

## `sources/llvm-project/clang/test/Driver/solaris-as.c`
Purpose: confirms Solaris uses GNU `gas` when assembling with `-fno-integrated-as`. The important observable is the external assembler executable name, covering both native and cross forms; integration role is tool selection in the Solaris toolchain. Risk: low, but executable-name matching is path-format sensitive.
