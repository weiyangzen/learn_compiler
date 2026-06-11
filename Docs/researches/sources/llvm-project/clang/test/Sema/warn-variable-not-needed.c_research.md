# Research: sources/llvm-project/clang/test/Sema/warn-variable-not-needed.c

Source group: `group-006060-b3a6baba302d`
Grouped report: `Docs/researches/groups/group-006060-b3a6baba302d_research.md`

## `sources/llvm-project/clang/test/Sema/warn-variable-not-needed.c`
No-diagnostic regression ensuring an internal variable referenced through an `extern` declaration is considered needed. The same `static int a;` is declared before and after `bar()`, which reads it. This guards against over-eager internal-declaration pruning.
