# Research: sources/llvm-project/clang/test/DebugInfo/CXX/method-spec.cpp

Source group: `group-005801-3e2dfa436307`
Grouped report: `Docs/researches/groups/group-005801-3e2dfa436307_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/method-spec.cpp`
Checks that an inline method definition used through a call site still produces DWARF with `DW_AT_specification` in the final assembly. It is another end-to-end DWARF property test rather than pure IR metadata, guarding specification/reference linkage for method definitions.
