# Research: sources/llvm-project/clang/test/DebugInfo/Generic/pseudo-probe.cpp

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/pseudo-probe.cpp`
Purpose: checks `-fpseudo-probe-for-profiling` causes debug subprograms to carry `linkageName`, matching mangled symbols. Important symbol is `foo`. Integration is pseudo-probe mode affecting emitted debug naming richness even in line-tables-only mode; risk is naming policy divergence.
