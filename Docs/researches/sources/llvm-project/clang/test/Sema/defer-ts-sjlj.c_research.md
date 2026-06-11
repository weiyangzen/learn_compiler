# Research: sources/llvm-project/clang/test/Sema/defer-ts-sjlj.c

Source group: `group-006053-011995a268a7`
Grouped report: `Docs/researches/groups/group-006053-011995a268a7_research.md`

## `sources/llvm-project/clang/test/Sema/defer-ts-sjlj.c`
GNU23 + `-fdefer-ts` + blocks test banning setjmp/longjmp families inside `_Defer`. The key symbols are the declared jump APIs, globals `x/y`, and nested block/defer scopes in `f`; it depends on builtin and libc spellings being recognized specially. Integration role is safety enforcement for nonlocal control transfer inside deferred cleanup; study note: the block body is allowed to mention these APIs until it enters a nested `_Defer`.
