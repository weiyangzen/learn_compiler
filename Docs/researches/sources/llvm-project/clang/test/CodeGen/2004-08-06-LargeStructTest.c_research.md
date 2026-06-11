# Research: sources/llvm-project/clang/test/CodeGen/2004-08-06-LargeStructTest.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2004-08-06-LargeStructTest.c`
Purpose: stress test for large generated struct layouts from macros. Important symbols are macros `A/B/C`, `struct foo` with hundreds of fields, and field access `xA1 + yFF + zC4`; risk is indexing/layout correctness at scale.
