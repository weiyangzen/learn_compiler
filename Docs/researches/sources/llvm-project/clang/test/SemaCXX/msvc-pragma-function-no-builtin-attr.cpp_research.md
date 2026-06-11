# Research: sources/llvm-project/clang/test/SemaCXX/msvc-pragma-function-no-builtin-attr.cpp

Source group: `group-006074-511779539651`
Grouped report: `Docs/researches/groups/group-006074-511779539651_research.md`

## `sources/llvm-project/clang/test/SemaCXX/msvc-pragma-function-no-builtin-attr.cpp`
- `Purpose / integration`: AST-dump test for `#pragma function(fabsf)` causing implicit `NoBuiltinAttr` attachment.
- `Key points`: `FileCheck` expects `NoBuiltinAttr` on `fabsf`, `bar`, and `main`, but not on deleted/defaulted class members. Integration role is pragma-to-AST attribute propagation.
