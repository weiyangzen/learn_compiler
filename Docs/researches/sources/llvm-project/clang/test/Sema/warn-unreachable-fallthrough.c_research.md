# Research: sources/llvm-project/clang/test/Sema/warn-unreachable-fallthrough.c

Source group: `group-006060-b3a6baba302d`
Grouped report: `Docs/researches/groups/group-006060-b3a6baba302d_research.md`

## `sources/llvm-project/clang/test/Sema/warn-unreachable-fallthrough.c`
Small C2x test ensuring `[[fallthrough]]` in unreachable code is diagnosed both as unreachable and specifically as an invalid fallthrough annotation placement. Multiple runs verify interaction between `-Wunreachable-code` and `-Wunreachable-code-fallthrough`. This is a targeted attribute/control-flow regression.
