# Research: sources/llvm-project/clang/test/DebugInfo/CXX/ptr-to-ptr.cpp

Source group: `group-005801-3e2dfa436307`
Grouped report: `Docs/researches/groups/group-005801-3e2dfa436307_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/ptr-to-ptr.cpp`
Tests pseudo-variable emission for intermediate pointer values under profiling-oriented debug info, covering chained dereferences, casts, references, array indexing, globals, and cases that should not synthesize extra variables. Important symbols are the artificial `DILocalVariable`s (`META1`..`META12`) and `#dbg_value` sites; this guards debugger-friendly reconstruction of transient pointer hops.
