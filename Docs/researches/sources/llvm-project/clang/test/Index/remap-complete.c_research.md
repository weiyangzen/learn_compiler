# Research: sources/llvm-project/clang/test/Index/remap-complete.c

Source group: `group-005832-0e8a67dcc5e5`
Grouped report: `Docs/researches/groups/group-005832-0e8a67dcc5e5_research.md`

## `sources/llvm-project/clang/test/Index/remap-complete.c`
Purpose: verify code completion honors `-remap-file`. Local code only defines `void f() {}`; the `RUN` line asks completion at line 6, column 2 while remapping this file to `Inputs/remap-complete-to.c`, and `CHECK` expects a completion result for `f0`. Dependency/integration role is entirely in the remap mechanism; study note: this test proves completion uses remapped buffer contents rather than on-disk text.
