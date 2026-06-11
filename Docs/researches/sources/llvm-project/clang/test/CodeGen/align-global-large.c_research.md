# Research: sources/llvm-project/clang/test/CodeGen/align-global-large.c

Source group: `group-005738-50db1d154e67`
Grouped report: `Docs/researches/groups/group-005738-50db1d154e67_research.md`

## `sources/llvm-project/clang/test/CodeGen/align-global-large.c`
Purpose: regression test for very large `aligned(...)` attributes on globals and locals. Important symbols/config: `x`, local `y`, alignment `0x100000`, and simple textual checks for `align 1048576`; integration is attribute parsing plus large-alignment IR emission on i686. Risks/study notes: this file exists because of a past crash; large numeric alignment handling is the main fragility.
