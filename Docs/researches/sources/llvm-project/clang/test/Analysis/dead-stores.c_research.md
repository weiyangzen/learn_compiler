# Research: sources/llvm-project/clang/test/Analysis/dead-stores.c

Source group: `group-005039-206141115555`
Grouped report: `Docs/researches/groups/group-005039-206141115555_research.md`

## `sources/llvm-project/clang/test/Analysis/dead-stores.c`
Broad C dead-store suite plus fix-it verification. Important knobs are `deadcode.DeadStores:ShowFixIts=true` and optional `WarnForDeadNestedAssignments=false`; the file covers defensive nulling, nested assignments, blocks, loops, VLAs, comma operators, globals, and macro-related heuristics.
