# Research: sources/llvm-project/clang/test/Analysis/html_diagnostics/control-arrows.cpp

Source group: `group-005040-d1077d9820b9`
Grouped report: `Docs/researches/groups/group-005040-d1077d9820b9_research.md`

## `sources/llvm-project/clang/test/Analysis/html_diagnostics/control-arrows.cpp`
- Purpose: validates SVG control-arrow rendering in HTML path diagnostics.
- Important symbols: `dereference`, `foobar`, specific `CHECK` counts for arrow paths and `arrowIndices`.
- Integration/risk notes: ensures only control-flow arrows get rendered as SVG paths while control-note bubbles remain in the HTML narrative.
