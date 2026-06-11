# Research: sources/llvm-project/clang/test/DebugInfo/Generic/ubsan-function-debuginfo.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/ubsan-function-debuginfo.c`
Purpose: validates `-fsanitize=function` debug annotation for both unprototyped and prototyped function-pointer calls. Important symbols are `call_no_prototype`, `call_prototype`, `!func_sanitize` metadata payloads, and artificial inline frame `__ubsan_check_function`. Integration spans sanitizer signature checks and debug metadata attachment; risk is magic constants and exact control-flow shape.
