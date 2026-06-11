# Research: sources/llvm-project/clang/test/SemaCXX/scope-check.cpp

Source group: `group-006076-001b9188e3a2`
Grouped report: `Docs/researches/groups/group-006076-001b9188e3a2_research.md`

## `sources/llvm-project/clang/test/SemaCXX/scope-check.cpp`
Very large jump-scope checking suite covering `goto`, indirect goto, switches, lifetime-extended temporaries, templates, GNU labels-as-values, MS SEH `__try/__except/__finally`, and statement-expressions with `break`/`continue`. Important namespaces `test0`–`test21`, `seh`, and `test_recovery` each target a different control-flow barrier. Integration role is scope/lifetime enforcement during control-flow analysis; risk is high because it mixes multiple front-end extensions and exception models in one file.
