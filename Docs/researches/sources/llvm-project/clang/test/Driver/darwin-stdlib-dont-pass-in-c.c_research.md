# Research: sources/llvm-project/clang/test/Driver/darwin-stdlib-dont-pass-in-c.c

Source group: `group-005808-5c9bf688d676`
Grouped report: `Docs/researches/groups/group-005808-5c9bf688d676_research.md`

## `sources/llvm-project/clang/test/Driver/darwin-stdlib-dont-pass-in-c.c`
Purpose: ensures `-stdlib=` is not forwarded to cc1 for C compilations on Darwin. Role: language-sensitive option forwarding guard. Risk: generic stdlib handling must stay C++-only.
