# Research: sources/llvm-project/clang/test/CodeGen/static-order.c

Source group: `group-005775-682b8a5fba0b`
Grouped report: `Docs/researches/groups/group-005775-682b8a5fba0b_research.md`

## `sources/llvm-project/clang/test/CodeGen/static-order.c`
Purpose: checks that repeated static declarations/definitions preserve the final nonzero initializer and do not regress to a `zeroinitializer`. `a` is declared twice, then defined with `{10}`, and `f()` reads `a.a`. Risk is declaration ordering bugs during global emission.
