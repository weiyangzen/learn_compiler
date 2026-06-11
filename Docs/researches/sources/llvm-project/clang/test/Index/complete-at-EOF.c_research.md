# Research: sources/llvm-project/clang/test/Index/complete-at-EOF.c

Source group: `group-005829-6ad39068cf29`
Grouped report: `Docs/researches/groups/group-005829-6ad39068cf29_research.md`

## `sources/llvm-project/clang/test/Index/complete-at-EOF.c`
Purpose: verifies completion works at physical EOF and immediately after the preamble in editing/caching mode. Integration: it uses an input file under `Inputs/complete-at-EOF.c` and checks that preamble handling does not suppress macro or typedef completions at boundary positions.
