# Research: sources/llvm-project/clang/test/Parser/check_cast.c

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/Parser/check_cast.c`
Purpose: sema test that casts involving structs are rejected in arithmetic/pointer contexts. `xxx = (struct foo)1;` and `i = (int)xxx;` should both diagnose misuse of struct types. Integration role is cast-type checking.
