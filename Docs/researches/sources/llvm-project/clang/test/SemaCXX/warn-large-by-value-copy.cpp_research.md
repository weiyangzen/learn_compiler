# Research: sources/llvm-project/clang/test/SemaCXX/warn-large-by-value-copy.cpp

Source group: `group-006082-5406baa9b008`
Grouped report: `Docs/researches/groups/group-006082-5406baa9b008_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-large-by-value-copy.cpp`
Purpose: tests `-Wlarge-by-value-copy=100` for oversized pass-by-value parameters and returns. Important symbols are size-threshold boundary structs (`S100`, `S101`), template instantiation (`TS<size>`, `foo_template`), and exclusion examples like arrays/NonPOD; integration is ABI-relevant object-size accounting and template note emission, with study note that NRVO-related false positives are explicitly called out.
