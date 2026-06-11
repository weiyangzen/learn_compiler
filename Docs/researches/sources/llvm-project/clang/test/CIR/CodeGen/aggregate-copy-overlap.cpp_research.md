# Research: sources/llvm-project/clang/test/CIR/CodeGen/aggregate-copy-overlap.cpp

Source group: `group-005051-003ca9f01820`
Grouped report: `Docs/researches/groups/group-005051-003ca9f01820_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/aggregate-copy-overlap.cpp`
Purpose: checks aggregate-copy size selection when subobjects may overlap due to `[[no_unique_address]]` and virtual-base layout. Symbols/config: `HasPadding`, `Outer`, `NonOverlapping`, `skip_tail_padding`, memcpy sizes `5` vs `8`. Deps/integration: C++ object layout, overlap analysis, CIR `emitAggregateCopy`. Risks/study notes: tail padding must be skipped only in potentially overlapping copies; this is subtle ABI/layout logic.
