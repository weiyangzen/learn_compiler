# Research: sources/llvm-project/clang/test/OpenMP/taskgroup_task_reduction_messages.cpp

Source group: `group-005981-7da41f098dae`
Grouped report: `Docs/researches/groups/group-005981-7da41f098dae_research.md`

## `sources/llvm-project/clang/test/OpenMP/taskgroup_task_reduction_messages.cpp`
- Purpose: Exhaustive diagnostics coverage for `taskgroup task_reduction`, including syntax errors, operator legality, object-type restrictions, versioned deprecation of `-`, array-section rules, sharing semantics, and template instantiation cases.
- Important symbols/configuration: many crafted types (`S1`..`S6`) encode incomplete types, private operators/ctors, non-assignable objects, threadprivate vars, const objects, and references; run matrix spans OpenMP 5.1, 5.2, and 6.0 to pin version-specific errors/warnings.
- Dependencies: OpenMP clause parsing/Sema, version gating, C++ overload/access rules, threadprivate semantics, reduction operator validation.
- Integration role: Acts as a semantic conformance suite for task reductions, especially where OpenMP rules intersect with C++ type system constraints.
- Risks: Very dense and diagnostic-fragile; a single parser recovery or wording adjustment can shift many expected diagnostics. Template instantiation paths add secondary failure modes.
- Study notes: Watch the explicit OpenMP 6.0 change where `-` ceases to be an accepted builtin reduction identifier; this file documents that transition clearly.
