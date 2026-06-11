# Research: sources/llvm-project/clang/test/Sema/warn-unreachable-ms.c

Source group: `group-006060-b3a6baba302d`
Grouped report: `Docs/researches/groups/group-006060-b3a6baba302d_research.md`

## `sources/llvm-project/clang/test/Sema/warn-unreachable-ms.c`
Windows/MS-extension CFG test for unreachable code inside `__try` / `__except` with `__leave`. It covers nested handlers, empty handlers, and ensuring filter expressions themselves are not marked unreachable. This is target/extension-specific control-flow coverage.
