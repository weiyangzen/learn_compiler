# Research: sources/llvm-project/clang/test/CodeGenCXX/mangle-requires.cpp

Source group: `group-005788-d39de060ea06`
Grouped report: `Docs/researches/groups/group-005788-d39de060ea06_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-requires.cpp`
Purpose: Itanium C++20 regression for requires-expression mangling. `f` and `g` encode simple, compound, type, and nested requirements; namespaces `GH147650`, `GH123854`, and `GH100774` extend this to requires inside lambdas and dependent captures. Integration role: ensures constraints contribute stable name components when they are part of a signature. Risk: AST-shape changes in requires lowering can rename templated entities unexpectedly.
