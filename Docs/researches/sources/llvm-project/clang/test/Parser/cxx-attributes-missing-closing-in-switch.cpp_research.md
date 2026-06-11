# Research: sources/llvm-project/clang/test/Parser/cxx-attributes-missing-closing-in-switch.cpp

Source group: `group-006020-242bef7ac6f4`
Grouped report: `Docs/researches/groups/group-006020-242bef7ac6f4_research.md`

## `sources/llvm-project/clang/test/Parser/cxx-attributes-missing-closing-in-switch.cpp`
- Purpose: verifies recovery when `[[fallthrough` is missing `]]` inside a `switch`.
- Key items: expects `expected ']'` then `expected statement`.
- Role / risks / notes: parser must resynchronize after malformed statement attribute without corrupting following `case` parsing.
