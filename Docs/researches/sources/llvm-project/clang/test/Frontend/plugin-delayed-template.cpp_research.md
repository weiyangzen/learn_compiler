# Research: sources/llvm-project/clang/test/Frontend/plugin-delayed-template.cpp

Source group: `group-005824-9066a5b0410c`
Grouped report: `Docs/researches/groups/group-005824-9066a5b0410c_research.md`

## `sources/llvm-project/clang/test/Frontend/plugin-delayed-template.cpp`
Purpose: regression that a plugin can force parsing of a delayed template and still see late-parsed declarations. Important symbol is `ForcedTemplate`; integration combines plugin hooks with `-fdelayed-template-parsing`.
