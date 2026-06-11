# Research: sources/llvm-project/clang/test/CodeGen/large-data-threshold.c

Source group: `group-005768-7765d6e6a3cd`
Grouped report: `Docs/researches/groups/group-005768-7765d6e6a3cd_research.md`

## `sources/llvm-project/clang/test/CodeGen/large-data-threshold.c`
Purpose: validates `-mlarge-data-threshold` metadata emission and its effect on x86_64 medium/large code model addressing. `static int i; int f(){ return i; }` is enough to distinguish `movabsq` usage in assembly and metadata presence in IR. Dependencies are x86 target registration, code model selection, and assembly output. Integration role: option plumbing from frontend to backend large-data handling. Risk: only medium/large models should care; small model must omit the metadata.
