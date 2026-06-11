# Research: sources/llvm-project/clang/test/CodeGen/strlen-inline-builtin-redecl.c

Source group: `group-005775-682b8a5fba0b`
Grouped report: `Docs/researches/groups/group-005775-682b8a5fba0b_research.md`

## `sources/llvm-project/clang/test/CodeGen/strlen-inline-builtin-redecl.c`
Purpose: ensures a clang-generated `strlen.inline` helper is not left behind once an external `strlen` definition appears. The `extern inline gnu_inline` `strlen` returns `1`, `mystrlen` uses it, then a real `strlen` definition returning `2` shadows it for `yourstrlen`. Risk is stale internal inline helpers surviving symbol shadowing.
