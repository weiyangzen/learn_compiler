# Research: sources/llvm-project/clang/test/OpenMP/master_taskloop_priority_messages.cpp

Source group: `group-005880-bfcd4f7292d4`
Grouped report: `Docs/researches/groups/group-005880-bfcd4f7292d4_research.md`

## `sources/llvm-project/clang/test/OpenMP/master_taskloop_priority_messages.cpp`
- Purpose: dedicated semantic/parsing test for `priority(...)` on `master taskloop`.
- Important symbols/configuration: mirrors the `num_tasks` structure but with `priority`, including malformed syntax, dependent expressions, duplicate clause rejection, bad identifiers, and the non-negative integer rule (`0` accepted, `-1` rejected).
- Dependencies/integration role: targets Clang’s task-priority clause checking specifically for `master taskloop`. Study notes/risk: because `priority` accepts zero while `num_tasks`/`grainsize` do not, this file guards an easy class of copy-paste validation bugs.
