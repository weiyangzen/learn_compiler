# Research: sources/llvm-project/clang/test/FixIt/fixit-unused-lambda-capture.cpp

Source group: `group-005822-cf9227a9e93f`
Grouped report: `Docs/researches/groups/group-005822-cf9227a9e93f_research.md`

## `sources/llvm-project/clang/test/FixIt/fixit-unused-lambda-capture.cpp`
Purpose: smaller applied-fix test for unused lambda captures in normal syntax and `this`/`*this` cases. Symbols/config: captures by value/reference, init-captures, macros. Deps/integration: source rewrite under C++17. Risks/study: tests semantic distinction where `*this` must stay if `this` is used in body.
