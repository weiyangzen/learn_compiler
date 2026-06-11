# Research: sources/llvm-project/clang/test/Sema/function-redecl.c

Source group: `group-006054-2cb2a6a25d76`
Grouped report: `Docs/researches/groups/group-006054-2cb2a6a25d76_research.md`

## `sources/llvm-project/clang/test/Sema/function-redecl.c`
Purpose: stress-tests redeclaration and scope rules for functions across prototypes, K&R definitions, linkage changes, shadowing, and symbol-kind conflicts. Important symbols/config: `g0`/`g1`/`g2`, nested `f1`, `extern` vs `static`, out-of-scope declarations, and `__typeof` on attributed functions; integration role is core Sema declaration-merging coverage; risk/study note: this file mixes old-style C compatibility with modern diagnostics, so prototype merging behavior is central.
