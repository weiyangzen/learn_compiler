# Research: sources/llvm-project/clang/test/CodeGen/2006-01-13-StackSave.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2006-01-13-StackSave.c`
Purpose: checks loops with per-iteration VLAs emit `llvm.stacksave`. Important symbols are `int VLA[i]; external(VLA);`; integration is dynamic stack restoration semantics.
