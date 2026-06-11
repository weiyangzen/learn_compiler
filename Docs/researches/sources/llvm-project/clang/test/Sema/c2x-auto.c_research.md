# Research: sources/llvm-project/clang/test/Sema/c2x-auto.c

Source group: `group-006051-906907c1e9a5`
Grouped report: `Docs/researches/groups/group-006051-906907c1e9a5_research.md`

## `sources/llvm-project/clang/test/Sema/c2x-auto.c`
Purpose: large semantic suite for C2x `auto` type deduction. It covers required initializers, deduction from casts/compound literals/string literals, qualifier stripping, pointer declarators as a Clang extension, array and initializer-list rejection, `nullptr`, shadowing/self-reference, `typeof` interactions, GNU statement expressions, and invalid usage in function return/prototype positions. Integration role: this is effectively the C frontend spec test for C2x `auto`. Risk/study note: many accepted cases still produce extension warnings, so this file documents both the standard core and Clang-specific affordances.
