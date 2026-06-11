# Research: sources/llvm-project/clang/test/CodeGen/profile-function-groups.c

Source group: `group-005773-2c105d421b7d`
Grouped report: `Docs/researches/groups/group-005773-2c105d421b7d_research.md`

## `sources/llvm-project/clang/test/CodeGen/profile-function-groups.c`
Purpose: checks `-fprofile-function-groups` and `-fprofile-selected-function-group` assign functions deterministically and mark non-selected functions `skipprofile`. Important symbols are `hoo`, `goo`, `boo`; dependency is function grouping in profile generation. Integration role: supports partitioned instrumentation workflows; risk is mostly around group hashing policy.
