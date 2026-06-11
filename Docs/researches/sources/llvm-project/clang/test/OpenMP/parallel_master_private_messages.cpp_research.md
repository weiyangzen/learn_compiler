# Research: sources/llvm-project/clang/test/OpenMP/parallel_master_private_messages.cpp

Source group: `group-005898-8b8437db78ed`
Grouped report: `Docs/researches/groups/group-005898-8b8437db78ed_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_master_private_messages.cpp`
- Purpose: diagnostics for `private(...)` on `parallel master`, including current-object member forms.
- Important symbols: classes `S1`-`S7`, `threadprivate` globals `h`/`A::x`, template `foomain`, and `main`.
- Configuration: `-verify`, both modes.
- Dependencies/integration: checks list syntax, incomplete types, constructor accessibility for privatization, `threadprivate` rejection, unexpected clause rejection (`copyprivate`), and member-expression allowance only for the current object/base.
- Risks: dependent/member name parsing is subtle; these cases are likely to fail if clause expression classification changes.
- Study notes: structurally similar to the taskloop-simd `private` test, but focused on directive-specific clause legality and without loop-associated rules.
