# Research: sources/llvm-project/clang/test/Sema/misleading-pragma-align-pack-diagnostics.c

Source group: `group-006055-c05e045d60a9`
Grouped report: `Docs/researches/groups/group-006055-c05e045d60a9_research.md`

## `sources/llvm-project/clang/test/Sema/misleading-pragma-align-pack-diagnostics.c`
- Purpose: tests warning quality around `#pragma align` / `#pragma pack` state leaking into included files.
- Key config: two runs with `ALIGN_SET_HERE` and `RECORD_ALIGN`; includes `pragma-align-pack1.h`.
- Integration/risk/study: diagnostic-source-location test for pragma state stacks; depends on include-boundary tracking rather than layout semantics alone.
