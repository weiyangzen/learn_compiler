# Research: sources/llvm-project/clang/test/CodeGenCXX/devirtualize-virtual-function-calls-final.cpp

Source group: `group-005784-ff3c0defd29d`
Grouped report: `Docs/researches/groups/group-005784-ff3c0defd29d_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/devirtualize-virtual-function-calls-final.cpp`
Purpose: extensive devirtualization coverage for final classes/functions, multiple inheritance, operator calls, destructors, vbase cases, and cases intentionally not devirtualized. Important namespaces are `Test1`..`Test11` and `TestVBase`; checks assert direct calls where Clang can prove the dynamic type and indirect calls where it cannot. Study note: this file documents both implemented and missing devirtualization opportunities.
