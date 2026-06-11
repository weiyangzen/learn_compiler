# Research: sources/llvm-project/clang/test/AST/ast-print-cconv-preserve.cpp

Source group: `group-005031-4251dbe5ccfd`
Grouped report: `Docs/researches/groups/group-005031-4251dbe5ccfd_research.md`

## `sources/llvm-project/clang/test/AST/ast-print-cconv-preserve.cpp`
Purpose: ensures AST-print preserves `preserve_none`, `preserve_all`, and `preserve_most` calling-convention attributes on function pointer declarations. Important symbols are pointer vars `none`, `all`, and `most`, and the expected output checks attribute placement/parenthesization. Risk is purely printer formatting but it matters for ABI-visible types.
