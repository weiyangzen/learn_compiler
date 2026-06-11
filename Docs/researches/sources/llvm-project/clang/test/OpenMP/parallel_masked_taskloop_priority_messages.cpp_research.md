# Research: sources/llvm-project/clang/test/OpenMP/parallel_masked_taskloop_priority_messages.cpp

Source group: `group-005897-d6dd242b206a`
Grouped report: `Docs/researches/groups/group-005897-d6dd242b206a_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_masked_taskloop_priority_messages.cpp`
Purpose: diagnostics for `priority(...)` on `parallel masked taskloop`. It checks parsing, duplicate clauses, expression validity, and the requirement that priority be a non-negative integer value. Integration role: enforces task-priority clause semantics on the combined directive; risk is small aside from wording changes.
