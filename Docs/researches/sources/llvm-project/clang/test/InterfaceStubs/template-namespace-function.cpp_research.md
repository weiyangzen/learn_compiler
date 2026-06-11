# Research: sources/llvm-project/clang/test/InterfaceStubs/template-namespace-function.cpp

Source group: `group-005833-fc5e0dfb02f5`
Grouped report: `Docs/researches/groups/group-005833-fc5e0dfb02f5_research.md`

## `sources/llvm-project/clang/test/InterfaceStubs/template-namespace-function.cpp`
Purpose: verifies instantiated template functions and namespace-qualified functions are exported with correct manglings. Important symbols: `baz::add<int>`, `baz::add<float>`, `qux::bar`, `fbar`. Integration: compares IFS symbols with actual object symbols. Risks/study: good reference for when template instantiations become externally visible via use sites.
