# Research: sources/llvm-project/clang/test/PCH/msvc-vector-deleting-destructors.cpp

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/PCH/msvc-vector-deleting-destructors.cpp`
Purpose: ABI-focused regression for MSVC vector-deleting destructor codegen, both with direct includes and via PCH. It depends on `Inputs/msvc-vector-deleting-dtors.h`, target triples for 32/64-bit Windows, and `FileCheck` of mangled destructor/delete calls, array cookie sizing, and class-vs-global delete selection. Integration role is that PCH must not perturb ABI-lowered IR.
