# Research: sources/llvm-project/clang/test/OpenMP/taskloop_firstprivate_messages.cpp

Source group: `group-005981-7da41f098dae`
Grouped report: `Docs/researches/groups/group-005981-7da41f098dae_research.md`

## `sources/llvm-project/clang/test/OpenMP/taskloop_firstprivate_messages.cpp`
- Purpose: Diagnostics suite for `taskloop firstprivate`.
- Important symbols/configuration: tests malformed clause syntax, invalid expressions, incomplete types, inaccessible constructors, array/object copying constraints, threadprivate rejection, interaction with `allocate`, loop-variable restrictions, conflicts with `private`/`reduction`, and uninitialized warnings on captured vars.
- Dependencies: OpenMP Sema for data-sharing clauses, C++ constructor/access control, threadprivate rules, clause interaction checks, uninitialized analysis.
- Integration role: Pins the legality rules for which entities may appear in `firstprivate` on taskloops, including how surrounding parallel-region sharing attributes affect acceptability.
- Risks: Many diagnostics are path-dependent and context-sensitive; changes in constructor selection notes or clause-conflict ordering can cause churn.
- Study notes: Good reference for predetermined data-sharing rules: taskloop induction variables cannot be `firstprivate`, and reduction vars from enclosing parallel constructs cannot reappear as task `firstprivate`.
