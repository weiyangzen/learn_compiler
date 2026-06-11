# Research: sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-fixits-pointer-deref.cpp

Source group: `group-006084-f5455fd44930`
Grouped report: `Docs/researches/groups/group-006084-f5455fd44930_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-fixits-pointer-deref.cpp`
Purpose: checks the simple `*p` to `p[0]` rewrite after pointer hardening. Scenarios include assignment, return, argument passing, and binary expressions, all gated by an initial `p[5]` use that makes `p` unsafe and fixable. Integration role is one of the smallest but most common operation rewrites in the fixer. Study note: declaration conversion and dereference rewriting are validated together.
