# Research: sources/llvm-project/clang/test/Analysis/html_diagnostics/relevant_lines/unused_header.c

Source group: `group-005040-d1077d9820b9`
Grouped report: `Docs/researches/groups/group-005040-d1077d9820b9_research.md`

## `sources/llvm-project/clang/test/Analysis/html_diagnostics/relevant_lines/unused_header.c`
- Purpose: ensures unrelated included headers do not pollute relevant-line maps.
- Important symbols: includes `header.h`, local bug in `f`, unrelated `v`.
- Integration/risk notes: report should only mention lines from the actually used source path.
