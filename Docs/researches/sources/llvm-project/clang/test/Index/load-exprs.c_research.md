# Research: sources/llvm-project/clang/test/Index/load-exprs.c

Source group: `group-005830-76f4619c8f1c`
Grouped report: `Docs/researches/groups/group-005830-76f4619c8f1c_research.md`

## `sources/llvm-project/clang/test/Index/load-exprs.c`
C expression-loading suite with both standard and Clang-extension constructs. It exercises typedef casts, `sizeof`, compound literals, GNU omitted-middle conditional `ptr ? : &x`, blocks with `__block` capture and nested block invocation, designated initializers into nested array members, and `__builtin_offsetof`; config is `-fblocks`. Integration is expression cursor coverage across extension-heavy C syntax, especially member/designator references.
