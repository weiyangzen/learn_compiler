# Research: sources/llvm-project/clang/test/PCH/debug-info-limited-struct.h

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/debug-info-limited-struct.h`
Purpose: fixture defining `struct foo { int i; };` and `func()` touching it. Dependencies/integration: enough use to require debug info for the full type. Risk/study note: simple by design.
