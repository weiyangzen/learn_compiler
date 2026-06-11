# Research: sources/llvm-project/clang/test/CodeGen/2002-04-10-StructParameters.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2002-04-10-StructParameters.c`
Purpose: smoke for passing structs by value and address with mixed scalar extraction. Important symbols are packed-like `foo`, `testE`, recursive `test2`, and `test3(&Y)`; risk is field ordering/ABI mismatch.
