# Research: sources/llvm-project/clang/test/Analysis/diagnostics/Inputs/include/report-issues-within-main-file.h

Source group: `group-005039-206141115555`
Grouped report: `Docs/researches/groups/group-005039-206141115555_research.md`

## `sources/llvm-project/clang/test/Analysis/diagnostics/Inputs/include/report-issues-within-main-file.h`
Support header for “report issues within main file” behavior. It defines `auto_ptr`, several divide-by-zero helpers, and macros that invoke them so the caller can test whether reports are attributed to the main file, a header, or a macro expansion.
