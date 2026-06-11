# Research: sources/llvm-project/clang/test/SemaCXX/cxx2a-consteval-default-params.cpp

Source group: `group-006069-2f5f4099b636`
Grouped report: `Docs/researches/groups/group-006069-2f5f4099b636_research.md`

## `sources/llvm-project/clang/test/SemaCXX/cxx2a-consteval-default-params.cpp`
Purpose: tests consteval/default-argument interaction, especially when lambdas hide immediate calls in default initializers or member initializers. Important symbols are undefined `consteval int undefined();`, `check_lambdas_used`, `InitWithLambda`, and GH62224/GH80630 regressions. Integration role is immediate-function propagation and default-argument evaluation timing; study the distinction between unused default initializers and ones forced by object/function construction.
