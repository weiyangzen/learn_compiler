# Research: sources/llvm-project/clang/test/DebugInfo/Generic/ubsan-trap-reason-builtin-unreachable.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/ubsan-trap-reason-builtin-unreachable.c`
Purpose: validates `__builtin_unreachable()` under UBSan emits trap reason `1` with the expected artificial message frame. Key symbol is `call_builtin_unreachable`. Integration is sanitizer lowering for unreachable; risk is exact message text.
