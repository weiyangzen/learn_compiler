# Research: sources/llvm-project/clang/test/CodeGen/disable-tail-calls.c

Source group: `group-005766-8fbf96395fc4`
Grouped report: `Docs/researches/groups/group-005766-8fbf96395fc4_research.md`

## `sources/llvm-project/clang/test/CodeGen/disable-tail-calls.c`
Purpose: confirms `-fno-optimize-sibling-calls` prevents recursive tail-call optimization. Function `find` is the only probe; integration role is attribute/IR generation affecting later optimization legality.
