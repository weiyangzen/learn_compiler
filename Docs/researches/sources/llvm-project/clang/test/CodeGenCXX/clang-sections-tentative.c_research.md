# Research: sources/llvm-project/clang/test/CodeGenCXX/clang-sections-tentative.c

Source group: `group-005783-a6722e084f10`
Grouped report: `Docs/researches/groups/group-005783-a6722e084f10_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/clang-sections-tentative.c`
C-mode regression for tentative definitions under `#pragma clang section`, ensuring the first attributed tentative definition keeps its chosen section while later pragmas affect later definitions only where appropriate. Key globals are `x/y/z` and `cx/cy/cz`; the risk is attaching section metadata to the wrong redeclaration or losing it on tentative merging.
