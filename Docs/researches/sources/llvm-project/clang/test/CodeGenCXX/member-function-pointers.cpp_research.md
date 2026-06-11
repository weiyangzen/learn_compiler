# Research: sources/llvm-project/clang/test/CodeGenCXX/member-function-pointers.cpp

Source group: `group-005789-0af2d96b0107`
Grouped report: `Docs/researches/groups/group-005789-0af2d96b0107_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/member-function-pointers.cpp`
A broad ABI/codegen suite for Itanium-style member-function pointers across LP64/LP32/ARM-like layouts, including globals, null values, virtual encodings, cross-casts with `this` adjustment, comparisons, conversions, and constant initializers in many inheritance shapes. Important symbols include global `pa*`, `pc*`, `PR*` namespaces, and test namespaces 7–11; this file’s study value is high because it documents concrete encoding rules (`ptr/int pair`, virtual slot markers, adjusted offsets) and highlights risks around target-specific representation changes and constant-expression folding.
