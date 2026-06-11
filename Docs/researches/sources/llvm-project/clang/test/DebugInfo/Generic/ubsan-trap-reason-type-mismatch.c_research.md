# Research: sources/llvm-project/clang/test/DebugInfo/Generic/ubsan-trap-reason-type-mismatch.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/ubsan-trap-reason-type-mismatch.c`
Purpose: checks alignment/null/object-size type-mismatch traps use reason `22` and expected artificial message. Key symbol is `type_mismatch(int *p)`. Integration is general type-mismatch UBSan instrumentation; risk is message wording.
