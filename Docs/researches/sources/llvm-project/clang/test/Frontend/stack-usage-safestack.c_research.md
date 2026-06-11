# Research: sources/llvm-project/clang/test/Frontend/stack-usage-safestack.c

Source group: `group-005824-9066a5b0410c`
Grouped report: `Docs/researches/groups/group-005824-9066a5b0410c_research.md`

## `sources/llvm-project/clang/test/Frontend/stack-usage-safestack.c`
Purpose: ensures `-fwarn-stack-size` behaves consistently with and without safe-stack sanitization. Integration is warning emission around computed frame size, not safe-stack lowering details.
