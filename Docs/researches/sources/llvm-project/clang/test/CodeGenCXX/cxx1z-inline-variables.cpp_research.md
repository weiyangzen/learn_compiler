# Research: sources/llvm-project/clang/test/CodeGenCXX/cxx1z-inline-variables.cpp

Source group: `group-005784-ff3c0defd29d`
Grouped report: `Docs/researches/groups/group-005784-ff3c0defd29d_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/cxx1z-inline-variables.cpp`
Purpose: validates C++17 inline variables, inline static data members, compatibility redeclarations, and inline variable-template initialization. Important symbols include `InlineAuto`, `PartialInlineAuto`, `compat`, `X<T>`, `Y<int>`, `b`, and variable template `d<T>`; checks focus on `linkonce_odr` vs `weak_odr`, COMDAT/guards, and dynamic init emission. Study note: this is a linkage-and-init-policy test more than a runtime behavior test.
