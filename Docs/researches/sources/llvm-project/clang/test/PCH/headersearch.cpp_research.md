# Research: sources/llvm-project/clang/test/PCH/headersearch.cpp

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/headersearch.cpp`
Purpose: tests that a PCH remains usable after the original headers are moved, with diagnostics still pointing at original source locations. Important symbols are generated headers `orig_sub.h`, `orig_sub2.h`, template `tf`, and TU triggers `qq(orig_sub)`, `foo` redeclaration, and `tf<int>()`. Dependencies/integration: header search remapping, source manager paths, and instantiation notes from imported PCH code. Risk/study note: path/source-location fidelity after relocation is the key behavior.
