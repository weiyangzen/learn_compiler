# Research: sources/llvm-project/clang/test/Parser/c2x-typeof-ext-warns.c

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/Parser/c2x-typeof-ext-warns.c`
Purpose: diagnostic-mode test for `typeof` and `typeof_unqual` spellings across C2x, C11, GNU11, and pedantic modes. It distinguishes underscored conforming extensions (`__typeof__`, `__typeof_unqual__`) from plain keywords that only standardize in C23. Integration role is compatibility-warning policy.
