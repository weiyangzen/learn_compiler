# Research: sources/llvm-project/clang/test/CodeGenCXX/cxx20-consteval-crash.cpp

Source group: `group-005784-ff3c0defd29d`
Grouped report: `Docs/researches/groups/group-005784-ff3c0defd29d_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/cxx20-consteval-crash.cpp`
Purpose: crash/regression coverage for several consteval cases: reference-returning constevals, prvalue elision, inline UDLs, virtual consteval methods, defaulted consteval ctors, and non-emission of immediate functions. Important namespaces are `PR50787`, `PR51484`, `Issue54578`, `Issue55065`, `GH60166`, `GH61142`; checks mostly assert absence of emitted consteval bodies and constant-folded runtime IR. Study note: this is a front-end constant-evaluation stability file, not a full semantic spec test.
