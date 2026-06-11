# Research: sources/llvm-project/clang/test/Sema/void_arg.c

Source group: `group-006058-08d13b801705`
Grouped report: `Docs/researches/groups/group-006058-08d13b801705_research.md`

## `sources/llvm-project/clang/test/Sema/void_arg.c`
- Purpose: validates function-type rules around `void` parameters and typedef-aliases to `void`.
- Important symbols: `typedef void Void;`, several `sizeof(int (...))` expressions, `bar(Void)`, and `f(const void)`.
- Dependencies/integration: plain `-verify`; exercises parser/Sema rules for “void must be first and only parameter” and qualifier bans on `void` parameters.
- Risks/study notes: useful for distinguishing a parameter of type `void` from the special empty-parameter-list marker syntax.
