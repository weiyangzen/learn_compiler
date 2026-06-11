# Research: sources/llvm-project/clang/test/DebugInfo/Generic/ubsan-trap-reason-nonnull-return.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/ubsan-trap-reason-nonnull-return.c`
Purpose: checks `returns_nonnull` violations trap with reason `17` and matching message frame. Key symbol is `must_return_nonnull`. Integration is attribute-based return checking; risk is epilogue placement/message text.
