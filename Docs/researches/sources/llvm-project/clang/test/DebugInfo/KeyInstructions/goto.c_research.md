# Research: sources/llvm-project/clang/test/DebugInfo/KeyInstructions/goto.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/KeyInstructions/goto.c`
Purpose: checks direct and indirect `goto` branches get key-instruction annotations. Important symbols are labels `dst1/dst2/dst3`, local label pointer `ptr`, and `test_goto`. Integration is control-transfer annotation for non-structured jumps; risk is low but sensitive to indirect-goto lowering.
