# Research: sources/llvm-project/clang/test/Parser/annotation-token-in-lexed-body.cpp

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/Parser/annotation-token-in-lexed-body.cpp`
Purpose: crash regression for pragmas appearing while recovering inside a lexed function body. The intentionally unterminated `struct S` / `void f()` is followed by `#pragma pack()`, and Clang should emit recovery diagnostics rather than mis-handle annotation tokens. Risk is parser state corruption between lexed bodies and pragma parsing.
