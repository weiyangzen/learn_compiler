# Research: sources/llvm-project/clang/test/DebugInfo/Generic/block-out-return.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/block-out-return.c`
Purpose: validates block parameter numbering when the ABI inserts an out-parameter for struct return. Important symbols are `BigStruct_t`, block `a`, and the checked argument numbers for `.block_descriptor` and `param`. This sits at the intersection of block ABI lowering and `DILocalVariable(arg:)`; risk is target ABI or numbering logic regressions.
