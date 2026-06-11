# Research: sources/llvm-project/clang/test/CodeGen/static-forward-decl-fun.c

Source group: `group-005775-682b8a5fba0b`
Grouped report: `Docs/researches/groups/group-005775-682b8a5fba0b_research.md`

## `sources/llvm-project/clang/test/CodeGen/static-forward-decl-fun.c`
Purpose: ensures a forward-declared `static` function can initialize globals both before and after its definition. `staticuse1` and `staticuse2` point at `staticfun`, which is defined in between. Risk is wrong linkage or inability to form an address constant before function body emission.
