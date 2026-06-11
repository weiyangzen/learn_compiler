# Research: sources/llvm-project/clang/test/Driver/unknown-std.c

Source group: `group-005820-c027e19d7699`
Grouped report: `Docs/researches/groups/group-005820-c027e19d7699_research.md`

## `sources/llvm-project/clang/test/Driver/unknown-std.c`
Negative diagnostic test for invalid C / Objective-C `-std=foobar`. The important payload is the ordered supported-standard notes, including aliases (`c89`, `gnu17`, `c23`, `c2y`), so this file guards both validation and user-facing help text stability.
