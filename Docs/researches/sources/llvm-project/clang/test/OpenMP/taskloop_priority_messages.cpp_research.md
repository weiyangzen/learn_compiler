# Research: sources/llvm-project/clang/test/OpenMP/taskloop_priority_messages.cpp

Source group: `group-005982-38e3558d9f95`
Grouped report: `Docs/researches/groups/group-005982-38e3558d9f95_research.md`

## `sources/llvm-project/clang/test/OpenMP/taskloop_priority_messages.cpp`
- Purpose/config: negative coverage for `priority(...)` clause parsing/validation on `taskloop`.
- Important symbols/dependencies: same test pattern as `num_tasks`; validates syntax recovery, duplicate `priority`, misuse of type names, and non-negative integer requirement (`0` accepted, `-1` rejected).
- Integration/risk/study notes: ensures `priority` semantics differ from `num_tasks`/`grainsize` in allowing zero; good study comparison for clause-specific integer constraints implemented by Sema.
