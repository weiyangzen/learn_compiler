# Research: sources/llvm-project/clang/test/DebugInfo/Generic/ubsan-trap-reason-float-cast-overflow.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/ubsan-trap-reason-float-cast-overflow.c`
Purpose: checks float-to-int cast overflow traps use reason `5` and the corresponding artificial message frame. Key symbol is `float_cast_overflow`. Integration is UBSan float-cast instrumentation plus debug annotation; risk is message-text stability.
