# Research: sources/llvm-project/clang/test/Driver/dynamic-linker.c

Source group: `group-005808-5c9bf688d676`
Grouped report: `Docs/researches/groups/group-005808-5c9bf688d676_research.md`

## `sources/llvm-project/clang/test/Driver/dynamic-linker.c`
Purpose: checks when Linux links include `-dynamic-linker` and when `-shared`/`-static` suppress it, plus `-rdynamic` export behavior. Role: linker-mode command construction contract. Risk: default link mode and flag interactions.
