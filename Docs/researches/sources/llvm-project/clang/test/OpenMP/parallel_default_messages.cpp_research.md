# Research: sources/llvm-project/clang/test/OpenMP/parallel_default_messages.cpp

Source group: `group-005894-1ab10b6c8690`
Grouped report: `Docs/researches/groups/group-005894-1ab10b6c8690_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_default_messages.cpp`
Purpose: Sema diagnostics coverage for `default(...)` on `parallel`, including OpenMP-version-specific rules.

Important symbols/configuration:
- Multiple `RUN` lines sweep OpenMP 3.0, 3.1, 4.0, 4.5, 5.0, 5.1, and 6.0 behavior, with `expected` vs `ge40` prefixes.
- File-level globals `x` and anonymous-namespace `y` are used to test default-sharing restrictions.
- `OMP51` and `OMP60` gates add newer `default(firstprivate)` / `default(private)` and variable-category modifier diagnostics.

Dependencies/integration role:
- Validates parser handling of missing/duplicate `default` clauses.
- Validates semantic propagation of `default(none)` to nested regions and variable-use diagnostics.
- Tracks new OpenMP 6.0 modifier syntax such as `default(shared: ...)`.

Risks:
- Version-gated expectations are easy to regress if the standard interpretation changes.
- This file is diagnostic-heavy and sensitive to exact wording and note attachment points.

Study notes:
- The most important semantic pattern is `default(none)` forcing explicit data-sharing attributes, including on nested parallel regions.
- `OMP60` cases are specifically about variable category modifiers being checked, not about ordinary `default(shared)` behavior.
- The trailing class `A` case is mostly a control that unrelated C++ errors still surface normally around OpenMP pragmas.
