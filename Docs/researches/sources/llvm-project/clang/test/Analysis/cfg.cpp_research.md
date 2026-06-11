# Research: sources/llvm-project/clang/test/Analysis/cfg.cpp

Source group: `group-005037-9ce4c615527d`
Grouped report: `Docs/researches/groups/group-005037-9ce4c615527d_research.md`

## `sources/llvm-project/clang/test/Analysis/cfg.cpp`
Purpose: core C++ CFG regression file comparing “warnings” CFG vs analyzer CFG via `cfg-rich-constructors=false/true`. Important content spans declarations, enum switches, builtin size, delete/delete[], noreturn destructors, placement new, lifetime extension, deleted union dtors, statement expressions, VLAs, comma temporaries, thread-local initialization, decomposition declarations, and PR18472 placement-new template regression. Integration role: baseline for differences between Sema CFG and analyzer CFG. Risks/study notes: many checks are dual-prefixed (`WARNINGS` vs `ANALYZER`), so edits here must preserve both models’ intended divergence.
