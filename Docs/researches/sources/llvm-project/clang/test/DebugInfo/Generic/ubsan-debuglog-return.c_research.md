# Research: sources/llvm-project/clang/test/DebugInfo/Generic/ubsan-debuglog-return.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/ubsan-debuglog-return.c`
Purpose: checks the UBSan nonnull-return handler call in a function epilogue carries a debug location, and that the final `ret` shares it. Important symbol is `allocate` with `returns_nonnull`. Integration is sanitizer epilogue instrumentation under line-tables-only; risk is missing or mismatched epilogue locations.
