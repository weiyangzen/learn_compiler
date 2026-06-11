# Research: sources/llvm-project/clang/test/OpenMP/parallel_for_firstprivate_messages.cpp

Source group: `group-005895-e4df70b3fa66`
Grouped report: `Docs/researches/groups/group-005895-e4df70b3fa66_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_for_firstprivate_messages.cpp`
Purpose: broad diagnostic coverage for `firstprivate(...)`, including parser errors, incomplete types, inaccessible copy constructors, threadprivate exclusion, loop-variable conflicts, and uninitialized-value warnings.

Important symbols/configuration: `xxx` checks warning propagation for uninitialized `fp`; classes `S1`..`S6` model incomplete, const, private-copy, and copyable cases; `h` and `A::x` are `threadprivate`; `foomain<S4,S5>` adds template-instantiated failures. Also mixes `firstprivate` with `allocate`, `lastprivate`, and outer `parallel` attributes.

Dependencies/integration: exercises OpenMP semantic checks plus ordinary C++ copy-constructor access control and reference/object identity tracking (`j`, `i`, loop vars).

Risks/study notes: this file is dense and intentionally overlaps multiple diagnostics on one line. Useful for understanding predetermined-private loop indices and why `threadprivate` variables cannot also be `firstprivate`.
