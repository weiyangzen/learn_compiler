# Research: sources/llvm-project/clang/test/VFS/fallback.c

Source group: `group-006096-c10e9f7e65af`
Grouped report: `Docs/researches/groups/group-006096-c10e9f7e65af_research.md`

## `sources/llvm-project/clang/test/VFS/fallback.c`
Purpose: tests `redirecting-with: fallback` directory remaps where one tree is preferred but missing files fall back to another. The split-file layout creates `UseFirst` and `Base` variants of `B.h`/`C.h`, and FileCheck confirms which source each include resolves from. Study note: unlike fallthrough, the virtual directory always names the preferred tree.
