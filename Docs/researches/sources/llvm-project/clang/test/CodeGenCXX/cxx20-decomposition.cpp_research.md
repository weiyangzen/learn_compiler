# Research: sources/llvm-project/clang/test/CodeGenCXX/cxx20-decomposition.cpp

Source group: `group-005784-ff3c0defd29d`
Grouped report: `Docs/researches/groups/group-005784-ff3c0defd29d_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/cxx20-decomposition.cpp`
Purpose: ensures structured bindings captured by lambdas in C++20 use the binding’s representation correctly. Important symbols are `S`, `f()`, and the synthesized lambda type; checks prove `i` is captured as a pointer/ref and `j` by value, then loaded accordingly in `operator()`. Risk: this is a focused ABI/layout test for structured-binding capture lowering.
