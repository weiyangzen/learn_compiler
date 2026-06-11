# Research: sources/llvm-project/clang/test/DebugInfo/CXX/lambda-expressions.cpp

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/lambda-expressions.cpp`
Purpose: checks debug info for global lambdas, `extern "C"` lambdas, local lambdas with value/reference/array captures, and their `operator()` subprograms. Key symbols are globals `var`, `cvar`, functions `a/b/c/d`, struct `D`, and capture members `x/y`. Integration is lambda-closure type construction and capture-member DI.
