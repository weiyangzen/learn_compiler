# Research: sources/llvm-project/clang/test/Analysis/html_diagnostics/relevant_lines/multifile.c

Source group: `group-005040-d1077d9820b9`
Grouped report: `Docs/researches/groups/group-005040-d1077d9820b9_research.md`

## `sources/llvm-project/clang/test/Analysis/html_diagnostics/relevant_lines/multifile.c`
- Purpose: relevant-lines mapping across source and included header.
- Important symbols: includes `header.h`, passes null `p` into `helper`.
- Integration/risk notes: expected map includes both the source file and header file IDs/lines.
