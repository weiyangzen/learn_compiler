# Research: sources/llvm-project/clang/test/DebugInfo/Generic/nodebug-attr.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/nodebug-attr.c`
Purpose: ensures `__attribute__((nodebug))` removes function debug info cleanly without malformed IR syntax, while callers still carry debug info. Important symbols are `foo` and `bar`. Integration is selective suppression of `!dbg` at function definition level; risk is accidental residual locations or parser-invalid define lines.
