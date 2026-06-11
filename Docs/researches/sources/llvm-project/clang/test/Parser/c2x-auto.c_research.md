# Research: sources/llvm-project/clang/test/Parser/c2x-auto.c

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/Parser/c2x-auto.c`
Purpose: comprehensive parser/sema matrix for C23 `auto` type deduction vs legacy storage-class `auto`. It stresses invalid member uses, enum bases, function return/parameter types, casts, compound literals, `_Atomic(auto)`, qualifier combinations, and interactions with `constexpr` and `typeof`. Integration role is one of the main new C23 declaration grammar tests.
