# Research: sources/llvm-project/clang/test/SemaTemplate/deduction-guide-partial-ordering.cpp

Source group: `group-006093-2d5ca3b57d7e`
Grouped report: `Docs/researches/groups/group-006093-2d5ca3b57d7e_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/deduction-guide-partial-ordering.cpp`
Purpose: minimal regression for partial ordering among deduction guides with equivalent constraints.

- Configuration: C++20 `-verify`, `expected-no-diagnostics`.
- Important symbols: template `s`, two explicit guides `s(T)->s<int>` and constrained `s(T)->s<int>`.
- Dependencies: CTAD guide ranking and partial ordering with requires clauses.
- Integration role: confirms no ambiguity when one guide is effectively at least as specialized / equivalent in a benign way.
- Risks: tiny test but sensitive to guide ordering bugs.
- Study notes: `auto const y = s(0);` is the only observation point.
