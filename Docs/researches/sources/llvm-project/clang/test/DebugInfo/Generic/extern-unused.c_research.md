# Research: sources/llvm-project/clang/test/DebugInfo/Generic/extern-unused.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/extern-unused.c`
Purpose: negative test that unused extern globals and function pointers do not produce debug declarations. Important symbols are `ch`, `ch2`, `foo`, `foo2`. Integration is dead declaration pruning; risk is policy changes toward more eager declaration emission.
