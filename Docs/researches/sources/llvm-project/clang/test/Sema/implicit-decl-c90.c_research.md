# Research: sources/llvm-project/clang/test/Sema/implicit-decl-c90.c

Source group: `group-006054-2cb2a6a25d76`
Grouped report: `Docs/researches/groups/group-006054-2cb2a6a25d76_research.md`

## `sources/llvm-project/clang/test/Sema/implicit-decl-c90.c`
Purpose: exercises old C90 implicit function declaration rules, scope effects, and later conflicts with explicit declarations. Important symbols/config: undeclared `g`/`h`, use in different scopes including statement expressions and `sizeof`, and final conflicting `float g(void);`; integration role is legacy dialect support and out-of-scope implicit-decl recovery; risk/study note: many errors are delayed until the name is reused outside the permissive context.
