# Research: sources/llvm-project/clang/test/Parser/c2x-typeof.c

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/Parser/c2x-typeof.c`
Purpose: direct parser/sema coverage for standardized `typeof` / `typeof_unqual` in C2x. It rejects expression forms without parentheses, accepts both expression and type forms with proper parentheses, and uses them in declarations, functions, structs, enum underlying types, nested forms, and a malformed block-looking construct. Integration role is final C23 grammar for `typeof`.
