# Research: sources/llvm-project/clang/test/DebugInfo/Generic/ubsan-trap-reason-div-rem-overflow.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/ubsan-trap-reason-div-rem-overflow.c`
Purpose: checks division/remainder overflow traps use reason `3` and the matching artificial message subprogram. Key symbol is `div_rem_overflow`. Integration is signed-overflow sanitizer trap annotation; risk is message naming drift.
