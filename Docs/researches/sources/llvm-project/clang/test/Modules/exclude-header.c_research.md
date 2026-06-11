# Research: sources/llvm-project/clang/test/Modules/exclude-header.c

Source group: `group-005838-576aa98aeaf5`
Grouped report: `Docs/researches/groups/group-005838-576aa98aeaf5_research.md`

## `sources/llvm-project/clang/test/Modules/exclude-header.c`
Purpose: tests module-map `exclude header` behavior by importing `x` and later `y`, with type `b` unavailable until the latter. Role: excluded-header visibility regression. Risk: minimal Objective-C-style import syntax.
