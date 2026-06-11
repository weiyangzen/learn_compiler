# Research: sources/llvm-project/clang/test/CodeGen/2003-08-29-BitFieldStruct.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2003-08-29-BitFieldStruct.c`
Purpose: checks bitfield access in a struct with surrounding scalars. Key symbol is `word_limit->final = (word_limit->final && word_limit->final);`; integration is load-mask-store generation.
