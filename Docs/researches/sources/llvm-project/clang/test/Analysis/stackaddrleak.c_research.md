# Research: sources/llvm-project/clang/test/Analysis/stackaddrleak.c

Source group: `group-005046-e97b1e3cfdb4`
Grouped report: `Docs/researches/groups/group-005046-e97b1e3cfdb4_research.md`

## `sources/llvm-project/clang/test/Analysis/stackaddrleak.c`
Purpose: older C-focused stack-leak regression set for globals, `alloca`, multiple globals, integer casts of stack addresses, lifetimebound, child-scope aggregates, and self-referencing blocks. Important symbols are global `p`, `f0/f1/f2`, `g` vs `g_no_lifetime_bound`, and `copy_self_referencing_block`. Integration role is escape detection across return channels and attributes; risk is crash/regression around copied blocks with self-capture.
