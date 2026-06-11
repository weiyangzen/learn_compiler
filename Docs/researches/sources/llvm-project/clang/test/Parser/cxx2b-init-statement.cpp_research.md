# Research: sources/llvm-project/clang/test/Parser/cxx2b-init-statement.cpp

Source group: `group-006020-242bef7ac6f4`
Grouped report: `Docs/researches/groups/group-006020-242bef7ac6f4_research.md`

## `sources/llvm-project/clang/test/Parser/cxx2b-init-statement.cpp`
- Purpose: C++23 init-statement support for alias declarations and rejection of unsupported `using enum` / using-declaration forms there.
- Key items: namespace `ns`, `for (using foo = int;...)`, `if/switch(using foo = int; ...)`, invalid `using ns::i`.
- Role / risks / notes: focused grammar evolution test for init-statements.
