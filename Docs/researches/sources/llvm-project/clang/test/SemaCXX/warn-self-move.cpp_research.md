# Research: sources/llvm-project/clang/test/SemaCXX/warn-self-move.cpp

Source group: `group-006082-5406baa9b008`
Grouped report: `Docs/researches/groups/group-006082-5406baa9b008_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-self-move.cpp`
Purpose: tests `-Wself-move` for assignments like `x = std::move(x)` and equivalent `static_cast<T&&>(x)`. Important symbols include globals, fields, aggregates, unqualified `move` with an extra warning, and a suggestion case where a parameter likely meant `this->x`; integration is source-identity tracking through move expressions.
