# Research: sources/llvm-project/clang/test/OpenMP/parallel_messages.cpp

Source group: `group-005905-b293c461b053`
Grouped report: `Docs/researches/groups/group-005905-b293c461b053_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_messages.cpp`
- Purpose: broad diagnostics test for plain `#pragma omp parallel` structure and statement semantics.
- Important symbols/configuration: checks stray top-level `parallel`, extra tokens after directive, invalid clause `ordered`, label/goto scoping, `break`/`continue` misuse inside outlined regions, `default(none)` data-sharing enforcement, forbidden `return` from a parallel region, and invalid attribute placement before a pragma.
- Dependencies: parser/sema only under `-fopenmp` and `-fopenmp-simd`. Includes a later template-heavy `parallel for default(none) if(a::b)` case to ensure normal C++ type errors still surface through OpenMP parsing.
- Integration role: serves as a general regression suite for directive placement and compound-statement handling around parallel regions, not a single clause.
- Risks: mixes OpenMP-specific and ordinary C++ diagnostics, so recovery changes can reorder or suppress expected messages. The label/goto tests are particularly sensitive to region outlining semantics.
- Study notes: useful baseline for how Clang treats `parallel` as a full structured-block construct, especially around control-flow barriers and `default(none)` capture rules.
