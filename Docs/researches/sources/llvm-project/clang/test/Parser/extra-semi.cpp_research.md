# Research: sources/llvm-project/clang/test/Parser/extra-semi.cpp

Source group: `group-006021-96852bca899e`
Grouped report: `Docs/researches/groups/group-006021-96852bca899e_research.md`

## `sources/llvm-project/clang/test/Parser/extra-semi.cpp`
- Purpose: hard parse-error coverage for semicolons appearing inside parentheses/brackets/braces where they are not allowed.
- Key details: malformed function parameter list, `while`, `for`, cast, array declarator, subscript, and initializer-list entries each have a targeted “unexpected ';'” diagnostic.
- Integration/risk/study notes: straightforward delimiter recovery test.
