# Research: sources/llvm-project/clang/test/DebugInfo/Generic/extern-call.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/extern-call.c`
Purpose: tests when extern function declarations need `DISubprogram` entries to support entry values or GDB tail-call reconstruction, and ensures they are not incorrectly stored in `retainedTypes`. Important symbols are externs `fn1`, `memcmp`, `__some_reserved_name`, and local caller `fn2`. Integration is declaration debug emission policy driven by optimization/tuning; risk is subtle consumer-policy changes.
