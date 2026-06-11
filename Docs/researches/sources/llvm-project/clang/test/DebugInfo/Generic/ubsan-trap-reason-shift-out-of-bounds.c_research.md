# Research: sources/llvm-project/clang/test/DebugInfo/Generic/ubsan-trap-reason-shift-out-of-bounds.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/ubsan-trap-reason-shift-out-of-bounds.c`
Purpose: validates shift exponent overflow traps use reason `20` and the expected message frame. Key symbol is `shift_out_of_bounds`. Integration is shift sanitizer lowering; risk is small.
