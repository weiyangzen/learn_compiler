# Research: sources/llvm-project/clang/test/OpenMP/master_taskloop_firstprivate_messages.cpp

Source group: `group-005879-664a94caebdb`
Grouped report: `Docs/researches/groups/group-005879-664a94caebdb_research.md`

## `sources/llvm-project/clang/test/OpenMP/master_taskloop_firstprivate_messages.cpp`
Purpose: semantic diagnostics for `firstprivate(...)` on `master taskloop`. It covers syntax, incomplete/non-copyable/private-copy-ctor types, threadprivate variables, references, arrays, clause conflicts, loop-variable restrictions, and allocator warnings.
Important symbols/configuration: allocator handle declarations, helper `xxx`, classes `S1`-`S6`, `threadprivate(h)`, namespace alias `B::x`, templated `foomain<S4,S5>`, and both nested parallel and standalone cases. Positive cases confirm allowed treatment of arrays, statics, and shared variables.
Dependencies/integration: relies on OpenMP data-sharing analysis, C++ copy-constructor accessibility/overload resolution, clause-conflict checking, and directive-specific allocator semantics. It also checks task/parallel interaction when a variable is already in a reduction clause.
Risks/study notes: failures can stem from ordinary C++ copy semantics just as much as OpenMP logic. This is the semantic counterpart to the heavy firstprivate codegen test above.
