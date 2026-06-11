# Research: sources/llvm-project/clang/test/Driver/aix-integrated-as.c

Source group: `group-005804-93a01b56ec26`
Grouped report: `Docs/researches/groups/group-005804-93a01b56ec26_research.md`

## `sources/llvm-project/clang/test/Driver/aix-integrated-as.c`
Purpose: asserts that integrated assembler is the AIX default, meaning cc1 emits objects directly and external `as` flags like `-a32/-a64` are absent. Integration role: complements `aix-as.c` by focusing on default mode. Risk is tied to whether driver output continues to expose `-emit-obj` in the same way.
