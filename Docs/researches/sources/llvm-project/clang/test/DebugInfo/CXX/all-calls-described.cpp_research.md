# Research: sources/llvm-project/clang/test/DebugInfo/CXX/all-calls-described.cpp

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/all-calls-described.cpp`
Purpose: policy test for when `DIFlagAllCallsDescribed` should appear on subprograms under different DWARF versions, optimization levels, debugger tuning, and DI kinds. Key symbols are declarations `declaration1/2`, `struct1`, `force_irgen`, and many RUN configurations. Integration role: compiler-level feature gating for call-site debug info.
