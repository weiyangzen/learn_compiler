# Research: sources/llvm-project/clang/test/DebugInfo/Generic/ubsan-trap-reason-load-invalid-value.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/ubsan-trap-reason-load-invalid-value.c`
Purpose: checks invalid-value loads (`bool` from arbitrary byte) trap with reason `10`. Important symbols are `bad_byte` and `load_invalid_value`. Integration is type-sanitizer instrumentation and debug reason annotation; risk is message wording.
