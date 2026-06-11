# Research: sources/llvm-project/clang/test/DebugInfo/Generic/ubsan-trap-reason-crash.cpp

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/ubsan-trap-reason-crash.cpp`
Purpose: negative regression documenting that some prologue-inserted null sanitizer traps still lack artificial trap-message debug frames. Important symbols are `Foo::target` and `caller`. Integration is a known limitation around early-prologue instrumentation; study note: this file is intentionally asserting absence of `__clang_trap_msg`.
