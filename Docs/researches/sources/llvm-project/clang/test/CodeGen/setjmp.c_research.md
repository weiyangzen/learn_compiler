# Research: sources/llvm-project/clang/test/CodeGen/setjmp.c

Source group: `group-005775-682b8a5fba0b`
Grouped report: `Docs/researches/groups/group-005775-682b8a5fba0b_research.md`

## `sources/llvm-project/clang/test/CodeGen/setjmp.c`
Purpose: verifies that `setjmp`-family APIs and `getcontext` are declared with LLVM `returns_twice` and are called normally from both C and C++. `f` allocates `jmp_buf`/`ucontext_t` and calls `setjmp`, `sigsetjmp`, `_setjmp`, `__sigsetjmp`, `_setjmpex`, and `getcontext`. Risk is optimizer unsoundness if any of these declarations lose `returns_twice`.
