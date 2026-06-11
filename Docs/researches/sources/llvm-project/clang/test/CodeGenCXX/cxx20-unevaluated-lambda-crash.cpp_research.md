# Research: sources/llvm-project/clang/test/CodeGenCXX/cxx20-unevaluated-lambda-crash.cpp

Source group: `group-005784-ff3c0defd29d`
Grouped report: `Docs/researches/groups/group-005784-ff3c0defd29d_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/cxx20-unevaluated-lambda-crash.cpp`
Purpose: regression for an unevaluated lambda used as a non-type template argument. Important symbols are `Issue57960::F`, `E<D>()`, and static `f = E<int>()`; the only check is successful emission of the instantiated helper symbol. Study note: this is crash coverage, so absence of complex checks is intentional.
