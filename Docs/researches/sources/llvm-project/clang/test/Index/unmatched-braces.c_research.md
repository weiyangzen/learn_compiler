# Research: sources/llvm-project/clang/test/Index/unmatched-braces.c

Source group: `group-005832-0e8a67dcc5e5`
Grouped report: `Docs/researches/groups/group-005832-0e8a67dcc5e5_research.md`

## `sources/llvm-project/clang/test/Index/unmatched-braces.c`
Purpose: parser-recovery test for cursor lookup in malformed code. `foo` contains `int x;` inside an unterminated `if`/function block, and `RUN` asks for the cursor at `x`; `CHECK` expects `VarDecl=x`. Study note: useful for understanding how resilient libclang cursor queries are under syntax errors.
