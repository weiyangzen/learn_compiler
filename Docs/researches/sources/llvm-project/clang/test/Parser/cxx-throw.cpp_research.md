# Research: sources/llvm-project/clang/test/Parser/cxx-throw.cpp

Source group: `group-006020-242bef7ac6f4`
Grouped report: `Docs/researches/groups/group-006020-242bef7ac6f4_research.md`

## `sources/llvm-project/clang/test/Parser/cxx-throw.cpp`
- Purpose: basic throw-expression parsing plus invalid use in exception-spec and expression contexts.
- Key items: various `throw` forms in `foo()`, bad `__extension__ throw 1`, `(void)throw`, `void f() throw(static);`.
- Role / risks / notes: small but useful for statement/expression grammar and deprecated dynamic-exception-spec parsing.
