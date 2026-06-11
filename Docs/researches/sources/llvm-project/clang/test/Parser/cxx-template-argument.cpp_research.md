# Research: sources/llvm-project/clang/test/Parser/cxx-template-argument.cpp

Source group: `group-006020-242bef7ac6f4`
Grouped report: `Docs/researches/groups/group-006020-242bef7ac6f4_research.md`

## `sources/llvm-project/clang/test/Parser/cxx-template-argument.cpp`
- Purpose: template-argument parsing and recovery suite, especially `>` token boundaries, missing args, and nested template-ids in bad contexts.
- Key items: `A<int+>`, namespace `greatergreater`, `PR5925`, `PR13210`, `pr16225add`, `PR18793`, `r360308_regression`, `GH95598`.
- Role / risks / notes: central test for right-angle handling across language modes and delayed template parsing. Study `> =`, `>>`, and non-type template arg expressions involving comparisons.
