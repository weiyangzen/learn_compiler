# Research: sources/llvm-project/clang/test/CodeGenCXX/member-init-struct.cpp

Source group: `group-005789-0af2d96b0107`
Grouped report: `Docs/researches/groups/group-005789-0af2d96b0107_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/member-init-struct.cpp`
Verification-only compile test for union/array/member-pointer initialization inside `C` constructors, using default initialization of `a`, `_Complex float c`, array `d`, and member pointer `e`. There are no `FileCheck` assertions; its role is “compiles without diagnostics” for structurally varied member initializers, especially anonymous union members and member-function-pointer zero-initialization.
