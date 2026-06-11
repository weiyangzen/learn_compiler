# Research: sources/llvm-project/clang/test/CXX/dcl.decl/dcl.meaning/dcl.fct/p2-cxx0x.cpp

Source group: `group-005092-83e5d8519f24`
Grouped report: `Docs/researches/groups/group-005092-83e5d8519f24_research.md`

## `sources/llvm-project/clang/test/CXX/dcl.decl/dcl.meaning/dcl.fct/p2-cxx0x.cpp`
Purpose: trailing-return-type syntax validation. It accepts ordinary `auto a() -> int` and nested function-pointer returns, but rejects qualifiers on the leading `auto`, parenthesized nesting of a trailing return, and a deduction-guide-like construct in `GH78694`. Integration is parser/Sema enforcement of trailing-return form.
