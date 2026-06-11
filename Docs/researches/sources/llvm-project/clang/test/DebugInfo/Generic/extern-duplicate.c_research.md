# Research: sources/llvm-project/clang/test/DebugInfo/Generic/extern-duplicate.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/extern-duplicate.c`
Purpose: ensures duplicate identical extern declarations do not create duplicate `DIGlobalVariable` nodes. Key symbol is `extern char ch;` repeated twice. Integration is declaration deduplication; risk is metadata uniquing regressions.
