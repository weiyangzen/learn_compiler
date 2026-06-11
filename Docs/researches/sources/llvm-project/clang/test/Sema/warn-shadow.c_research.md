# Research: sources/llvm-project/clang/test/Sema/warn-shadow.c

Source group: `group-006060-b3a6baba302d`
Grouped report: `Docs/researches/groups/group-006060-b3a6baba302d_research.md`

## `sources/llvm-project/clang/test/Sema/warn-shadow.c`
Broad `-Wshadow` coverage for globals, locals, block scopes, block parameters, enum constants, externs, and static locals. It also checks non-warning cases like function declarations and builtin-like names, and includes hard errors for conflicting static/non-static redeclarations. This is the main semantic-shadowing regression suite rather than a fix-it test.
