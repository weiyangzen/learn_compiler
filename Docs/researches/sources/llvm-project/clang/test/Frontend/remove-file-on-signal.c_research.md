# Research: sources/llvm-project/clang/test/Frontend/remove-file-on-signal.c

Source group: `group-005824-9066a5b0410c`
Grouped report: `Docs/researches/groups/group-005824-9066a5b0410c_research.md`

## `sources/llvm-project/clang/test/Frontend/remove-file-on-signal.c`
Purpose: ensures partially written output files are removed after a forced frontend crash. Integration is crash cleanup around output emission; `#pragma clang __debug crash` intentionally aborts compilation.
