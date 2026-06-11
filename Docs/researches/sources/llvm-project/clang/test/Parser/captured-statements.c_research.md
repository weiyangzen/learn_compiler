# Research: sources/llvm-project/clang/test/Parser/captured-statements.c

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/Parser/captured-statements.c`
Purpose: parser test for `#pragma clang __debug captured`. One case includes extra trailing tokens and should warn; another omits the required following compound statement and should error. Integration role is pragma syntax and immediate-body expectations.
