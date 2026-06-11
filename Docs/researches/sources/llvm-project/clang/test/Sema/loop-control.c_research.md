# Research: sources/llvm-project/clang/test/Sema/loop-control.c

Source group: `group-006054-2cb2a6a25d76`
Grouped report: `Docs/researches/groups/group-006054-2cb2a6a25d76_research.md`

## `sources/llvm-project/clang/test/Sema/loop-control.c`
Purpose: ensures `break` and `continue` inside GNU statement expressions are diagnosed relative to the actual surrounding loop/switch structure. Important symbols/config: many `pr8880_*` cases across `for`, `while`, `do`, nested loops, and switches, plus some intentionally valid inner-loop/switch cases; integration role is control-flow statement context tracking during statement-expression parsing; risk/study note: the main subtlety is that the statement expression itself is not the loop body.
