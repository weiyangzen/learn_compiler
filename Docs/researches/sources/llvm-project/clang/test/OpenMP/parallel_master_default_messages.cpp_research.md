# Research: sources/llvm-project/clang/test/OpenMP/parallel_master_default_messages.cpp

Source group: `group-005898-8b8437db78ed`
Grouped report: `Docs/researches/groups/group-005898-8b8437db78ed_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_master_default_messages.cpp`
- Purpose: diagnostics for `default(...)` on `parallel master`, including OpenMP 5.1 additions.
- Important symbols: TU-scope statics `x` and anonymous-namespace `y`, plus nested `parallel master` blocks in `main`.
- Configuration: OpenMP 5.0 base run plus `OMP51` runs to validate `default(firstprivate)` and `default(private)` behavior.
- Dependencies/integration: tests accepted keywords (`none/shared/private/firstprivate`), duplicate-clause rejection, and enforcement that `default(none)`-style modes require explicit data-sharing for captured variables.
- Risks: version-gated diagnostics make this sensitive to spec-mode handling.
- Study notes: the `OMP51` block shows that even newer `default(firstprivate/private)` modes still force explicit treatment of namespace/TU-scope statics in this context.
