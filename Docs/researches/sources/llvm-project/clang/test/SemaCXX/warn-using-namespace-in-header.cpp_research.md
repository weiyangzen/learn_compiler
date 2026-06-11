# Research: sources/llvm-project/clang/test/SemaCXX/warn-using-namespace-in-header.cpp

Source group: `group-006085-b95e6bbab439`
Grouped report: `Docs/researches/groups/group-006085-b95e6bbab439_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-using-namespace-in-header.cpp`
`-Wheader-hygiene` test for `using namespace` directives in header global context, including macro expansion, linkage blocks, line markers, and the self-include header/source split. The key risk it covers is confusing header context with namespace/function-local or source-file context.
