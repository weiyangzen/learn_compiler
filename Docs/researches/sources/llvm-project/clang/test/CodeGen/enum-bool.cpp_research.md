# Research: sources/llvm-project/clang/test/CodeGen/enum-bool.cpp

Source group: `group-005766-8fbf96395fc4`
Grouped report: `Docs/researches/groups/group-005766-8fbf96395fc4_research.md`

## `sources/llvm-project/clang/test/CodeGen/enum-bool.cpp`
Purpose: tests C++ enum and scoped-enum lowering when the underlying type is `bool`. Namespaces `A`-`D` compare normal and `: bool` enums; study note is ABI return type changes to `i1 zeroext` for bool-based enums.
