# Research: sources/llvm-project/clang/test/SemaCXX/cxx20-warn-dangling-paren-list-agg-init.cpp

Source group: `group-006069-2f5f4099b636`
Grouped report: `Docs/researches/groups/group-006069-2f5f4099b636_research.md`

## `sources/llvm-project/clang/test/SemaCXX/cxx20-warn-dangling-paren-list-agg-init.cpp`
Purpose: checks warnings for dangling references created by parenthesized aggregate initialization, contrasted with safe list-initialization lifetime extension. Important symbols are aggregates `A`, `B`, nested `C`/`D`, and calls/returns that intentionally produce dangling `int&&` or `const int&`. Integration role is warning analysis around C++20 paren-init aggregates; study the “same full-expression, so no warning” exceptions.
