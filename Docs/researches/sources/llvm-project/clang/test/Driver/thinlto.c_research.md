# Research: sources/llvm-project/clang/test/Driver/thinlto.c

Source group: `group-005819-7170f58a472f`
Grouped report: `Docs/researches/groups/group-005819-7170f58a472f_research.md`

## `sources/llvm-project/clang/test/Driver/thinlto.c`
Purpose: checks that `-flto=thin` changes the compile phase output to `lto-bc` and that compile+link adds a linker phase consuming it. Integration role is basic ThinLTO phase-graph construction. Risk: small but foundational for all later ThinLTO behavior.
