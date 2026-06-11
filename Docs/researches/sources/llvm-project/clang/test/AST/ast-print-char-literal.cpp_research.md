# Research: sources/llvm-project/clang/test/AST/ast-print-char-literal.cpp

Source group: `group-005031-4251dbe5ccfd`
Grouped report: `Docs/researches/groups/group-005031-4251dbe5ccfd_research.md`

## `sources/llvm-project/clang/test/AST/ast-print-char-literal.cpp`
Purpose: tests AST-print spelling of character literals across UTF/wide prefixes and hex escapes, including template non-type arguments. Important symbols are `c` through `j`, template `h`, and call `h<u8'2'>()`. Study note: useful for confirming lowercase escape canonicalization (`'\xff'`) and preservation of `u8` prefix in NTTP printing.
