# Research: sources/llvm-project/clang/test/PCH/nonvisible-external-defs.h

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/PCH/nonvisible-external-defs.h`
Helper header with function `f` containing `extern int g(int, int);`. That declaration is not top-level-visible in the ordinary source text sense, so the test ensures Clang still records it for later diagnostics. Study note: it is specifically probing semantic, not lexical, visibility.
